# **PostgreSQL — Relational database management and transaction processing**

> SQL · Database architecture · ACID · Indexes · Transactions

**Covers**

1. Relational database foundations and relational algebra.
2. PostgreSQL architecture and internal processes.
3. Client-server architecture and connection lifecycle.
4. SQL fundamentals and advanced SQL.
5. Data types, domains, arrays, JSON and JSONB.
6. Schemas, tables, constraints, and relationships.
7. Primary keys, foreign keys, unique constraints, and normalization.
8. Database design and ER modeling.
9. Transactions and ACID properties.
10. Isolation levels, MVCC, and concurrency control.
11. Locks, deadlocks, and transaction management.
12. Indexes: B-tree, Hash, GIN, GiST, BRIN, and expression indexes.
13. Query planner, optimizer, execution plans, and `EXPLAIN ANALYZE`.
14. Joins, subqueries, CTEs, window functions, and recursive queries.
15. Views, materialized views, functions, procedures, and triggers.
16. Partitioning and large-scale data management.
17. WAL, checkpoints, replication, and recovery.
18. Backup, restore, PITR, and high availability.
19. Security, roles, privileges, row-level security, and auditing.
20. Performance tuning and connection pooling.
21. PostgreSQL extensions and ecosystem.
22. Integration with Rust, Python, Django, and SQLAlchemy.
23. Migrations, testing, production deployment, and monitoring.
24. Practical database architecture for payment and transaction systems.

The emphasis will be on understanding PostgreSQL as an actual database engine, not merely learning SQL syntax or using an ORM.


## **1. Introduction: What is PostgreSQL?**

PostgreSQL is an open-source, object-relational database management system (ORDBMS) designed for reliable data storage, querying, concurrency, transactional integrity, extensibility, and large-scale application workloads.

It is commonly used for:

- Financial transaction systems.
- Payment processing platforms.
- Banking and fintech applications.
- Enterprise resource planning systems.
- Web applications and REST APIs.
- Internet of Things platforms.
- Geospatial applications.
- Data analytics and reporting.
- Event and telemetry storage.
- Multi-tenant SaaS applications.
- Scientific and research systems.
- Distributed application backends.

PostgreSQL is more than a relational database that understands SQL. It provides a sophisticated database engine with transaction management, multi-version concurrency control, multiple index types, query optimization, replication, extensible data types, stored procedures, and recovery facilities.

### **1.1 Why PostgreSQL matters**

PostgreSQL is particularly valuable because it combines strong data integrity with considerable flexibility.

| Capability            | Description                                                                                          |
| --------------------- | ---------------------------------------------------------------------------------------------------- |
| Relational data model | Organizes structured data through tables and relationships.                                          |
| ACID transactions     | Provides transactional consistency and durability guarantees under configured operating assumptions. |
| MVCC                  | Supports concurrent readers and writers through multiple data versions.                              |
| Advanced SQL          | Supports joins, CTEs, recursive queries, window functions, and complex aggregations.                 |
| Referential integrity | Enforces relationships using constraints and foreign keys.                                           |
| Extensibility         | Supports custom types, operators, functions, and extensions.                                         |
| JSON support          | Supports JSON and binary-oriented JSONB data.                                                        |
| Indexing              | Provides several index structures for different access patterns.                                     |
| Replication           | Supports physical and logical replication.                                                           |
| Recovery              | Supports WAL, crash recovery, backup, and point-in-time recovery.                                    |
| Security              | Provides roles, privileges, row-level security, and authentication controls.                         |
| Geospatial support    | PostGIS enables advanced spatial storage and querying.                                               |

### **1.2 PostgreSQL as an object-relational database**

A conventional relational model uses tables, rows, columns, keys, and relationships.

PostgreSQL retains this model but supports additional capabilities such as:

- User-defined types.
- Composite types.
- Arrays.
- Range types.
- JSONB.
- Custom operators.
- Function overloading.
- Inheritance.
- Extension-defined data types.

These capabilities allow it to handle both strongly structured business data and more flexible application data.

However, flexibility does not mean every application should store everything in JSONB. Relational modeling, constraints, and well-defined data types remain essential.

## **2. PostgreSQL versions and current release status**

As of **November, 2026**, the latest official release announcement available in the PostgreSQL news archive reports:

| Version            | Status                                                     |
| ------------------ | ---------------------------------------------------------- |
| PostgreSQL 19 RC 2 | Release candidate                                          |
| PostgreSQL 18.7    | Latest generally released stable major version             |
| PostgreSQL 17.12   | Supported maintenance release                              |
| PostgreSQL 16.16   | Supported maintenance release                              |
| PostgreSQL 15.20   | Supported maintenance release                              |
| PostgreSQL 14.25   | Final maintenance release; support ended November 12, 2026 |


**Practical recommendation:** Learn against PostgreSQL 18, understand the migration implications of PostgreSQL 19, and use an officially released, supported production version.

### **2.1 Important PostgreSQL generations**

| Version          | Notable development themes                                                                     |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| PostgreSQL 9.x   | Replication, JSON, major scaling and administration developments.                              |
| PostgreSQL 10–11 | Declarative partitioning, logical replication, stored procedure improvements.                  |
| PostgreSQL 12–13 | More partitioning capabilities, indexing and query improvements.                               |
| PostgreSQL 14–15 | Performance, SQL capabilities, security, and operational improvements.                         |
| PostgreSQL 16    | Query execution, logical replication, monitoring, and parallelism improvements.                |
| PostgreSQL 17    | Vacuum and memory improvements, backup and replication enhancements.                           |
| PostgreSQL 18    | Further performance, I/O, indexing, and monitoring improvements.                               |
| PostgreSQL 19    | Development includes additional maintenance, planner, replication, and execution improvements. |

Useful official references:

- [PostgreSQL documentation](https://www.postgresql.org/docs/?utm_source=chatgpt.com)
- [Release notes](https://www.postgresql.org/docs/current/release.html?utm_source=chatgpt.com)
- [Versioning policy](https://www.postgresql.org/support/versioning/?utm_source=chatgpt.com)

# **3. Database fundamentals**

## **3.1 What is a database?**

A database is an organized collection of data that can be stored, queried, modified, and managed.

A database management system (DBMS) provides the mechanisms to manage that data.

A DBMS typically handles:

- Data storage.
- Query execution.
- Concurrency.
- Consistency.
- Access control.
- Transaction management.
- Recovery.
- Backup.
- Indexing.
- Data integrity.

### **Types of database systems**

| Database category | Data model                     | Examples                 |
| ----------------- | ------------------------------ | ------------------------ |
| Relational        | Tables and relationships       | PostgreSQL, MySQL        |
| Key-value         | Keys mapped to values          | Redis                    |
| Document          | JSON-like documents            | MongoDB                  |
| Wide-column       | Column-family storage          | Cassandra                |
| Graph             | Nodes and relationships        | Neo4j                    |
| Time-series       | Timestamp-oriented records     | TimescaleDB, InfluxDB    |
| Search engine     | Inverted-index-oriented search | Elasticsearch            |
| Object database   | Persistent objects             | Specialized object DBMSs |

PostgreSQL primarily uses a relational model but has extensibility that supports some document-oriented, geospatial, time-series, and analytical workloads.

## **3.2 Database versus DBMS versus database server**

These terms are related but not identical.

**Database**

The organized data itself.

**DBMS**

The software that manages databases.

**Database server**

The running service/process accepting database connections and executing requests.

**Database client**

The software that communicates with the server.

Examples:

```
Client:
    Python / Rust / psql / DBeaver

       |
       | SQL protocol
       v

PostgreSQL server
       |
       +---- Database A
       |
       +---- Database B
       |
       +---- Database C
```

## **3.3 SQL**

SQL (Structured Query Language) is the primary language used to define, query, and manipulate relational databases.

SQL has several major command categories:

| Category | Full name                    | Purpose                                                             |
| -------- | ---------------------------- | ------------------------------------------------------------------- |
| DDL      | Data Definition Language     | Define database objects.                                            |
| DML      | Data Manipulation Language   | Insert and modify data.                                             |
| DQL      | Data Query Language          | Retrieve data; commonly classified within DML in formal treatments. |
| DCL      | Data Control Language        | Control access privileges.                                          |
| TCL      | Transaction Control Language | Control transactions.                                               |

Examples:

**DDL**

```sql
CREATE TABLE users (...);

ALTER TABLE users ...;

DROP TABLE users;
```

**DML**

```sql
INSERT INTO users ...;

UPDATE users ...;

DELETE FROM users ...;
```

**Querying**

```sql
SELECT * FROM users;
```

**DCL**

```sql
GRANT SELECT ON users TO reporting_user;

REVOKE SELECT ON users FROM reporting_user;
```

**TCL**

```sql
BEGIN;

COMMIT;

ROLLBACK;
```

# **4. Relational database theory**

PostgreSQL is built around the relational database model, so understanding relational theory will make database design and SQL behavior much easier to reason about.

## **4.1 Relation**

A relation is a mathematical representation of a set of tuples over attributes.

In practical SQL terminology, a table approximates this concept.

Consider:

**users**

| user_id | name  | email              |
| ------- | ----- | ------------------ |
| 1       | Alice | alice\@example.com |
| 2       | Bob   | bob\@example.com   |
| 3       | Carol | carol\@example.com |

The table has:

- A relation or table name.
- Attributes or columns.
- Tuples or rows.
- Domains describing permitted values.

A SQL table can contain duplicate rows unless constraints prevent them, so it is not exactly identical to the pure mathematical relation model.

## **4.2 Attribute**

An attribute is a named property of a relation.

For `users`:

- `user_id`
- `name`
- `email`

In SQL, attributes are columns.

## **4.3 Tuple**

A tuple represents one collection of attribute values.

In SQL, this is a row.

Example:

```
(1, 'Alice', 'alice@example.com')
```

## **4.4 Domain**

A domain describes the permitted values of an attribute.

For example:

```
amount:
    positive decimal values

currency:
    approved currency codes

status:
    SUCCESS | FAILED | PENDING
```

PostgreSQL can enforce domains through:

- Data types.
- `NOT NULL`.
- `CHECK`.
- `ENUM`.
- `CREATE DOMAIN`.
- Foreign keys.
- Unique constraints.

## **4.5 Keys**

Keys identify rows and represent relationships.

### **Superkey**

Any set of columns that uniquely identifies a row.

### **Candidate key**

A minimal superkey.

### **Primary key**

The selected candidate key used as the table's principal identifier.

### **Alternate key**

A candidate key that is not selected as the primary key.

### **Foreign key**

A column or set of columns referencing a key in another table, or in certain designs the same table.

### **Composite key**

A key formed from multiple columns.

Example:

```sql
CREATE TABLE merchant_terminal (
    merchant_id BIGINT NOT NULL,
    terminal_id BIGINT NOT NULL,

    PRIMARY KEY (merchant_id, terminal_id)
);
```

Both columns together identify a row.

## **4.6 Integrity constraints**

Database integrity is the property that stored data satisfies defined correctness rules.

Five useful categories:

| Constraint            | Purpose                                                 |
| --------------------- | ------------------------------------------------------- |
| Domain integrity      | Values must conform to permitted data types and ranges. |
| Entity integrity      | Rows have valid identifiers.                            |
| Referential integrity | Relationships reference valid records.                  |
| Uniqueness integrity  | Defined unique values are not duplicated.               |
| Business integrity    | Data satisfies application-specific rules.              |

Example:

```sql
CREATE TABLE merchants (
    merchant_id BIGINT PRIMARY KEY,

    merchant_name TEXT NOT NULL,

    email TEXT UNIQUE,

    status TEXT NOT NULL
        CHECK (status IN ('ACTIVE', 'SUSPENDED', 'CLOSED'))
);
```

Database constraints protect the integrity of data even when multiple applications or services access the same database.

**Important engineering principle:** Critical integrity rules should not exist only in frontend validation or application code. Enforce appropriate invariants at the database boundary as well.

# **5. Relational algebra and relational operations**

Relational algebra provides a theoretical foundation for understanding how database queries manipulate relations.

PostgreSQL translates SQL into an internal query representation and execution plan. A fundamental knowledge of relational operators helps you reason about query design and optimization.

## **5.1 Selection**

Selection filters rows based on a condition.

Mathematically:

$[ \sigma ({\text{condition}})(R) ]$

SQL:

```sql
SELECT *
FROM transactions
WHERE status = 'SUCCESS';
```

This selects rows satisfying the condition.

## **5.2 Projection**

Projection selects particular attributes.

$[ \pi ({\text{attributes}})(R)]$

SQL:

```sql
SELECT transaction_id, amount
FROM transactions;
```

## **5.3 Union**

Union combines compatible relations while removing duplicate rows.

```sql
SELECT merchant_id FROM online_merchants

UNION

SELECT merchant_id FROM physical_merchants;
```

`UNION ALL` retains duplicates and typically avoids the extra duplicate-elimination step.

## **5.4 Difference**

Returns rows present in the first relation but not the second.

```sql
SELECT merchant_id FROM merchants

EXCEPT

SELECT merchant_id FROM suspended_merchants;
```

## **5.5 Intersection**

Returns rows present in both relations.

```sql
SELECT merchant_id FROM online_merchants

INTERSECT

SELECT merchant_id FROM active_merchants;
```

## **5.6 Cartesian product**

Combines every row of one relation with every row of another relation.

SQL:

```sql
SELECT *
FROM products
CROSS JOIN regions;
```

If the first relation has $(m)$ rows and the second has $(n)$ rows:

$[ \text{Result cardinality} = m \times n ]$

This can create extremely large results when used without care.

## **5.7 Join**

A join combines related records.

```sql
SELECT
    t.transaction_id,
    m.merchant_name
FROM transactions t
JOIN merchants m
    ON t.merchant_id = m.merchant_id;
```

Joins are one of the most important capabilities in relational database systems.

# **6. PostgreSQL architecture**

To understand PostgreSQL properly, think of it as a server engine comprising several collaborating subsystems.

These include:

- Connection management.
- Authentication.
- Query parsing.
- Query analysis and rewriting.
- Query optimization.
- Query execution.
- Shared memory and buffer management.
- Transaction processing.
- WAL generation.
- Background maintenance.
- Storage management.
- Replication.
- Crash recovery.

## **6.1 PostgreSQL high-level architecture**

![](./assets/psql_architecture.jpg)

Conceptual architecture:

**Client applications**

Python · Rust · psql · JDBC · application servers

PostgreSQL wire protocol

**PostgreSQL connection handling**

Authentication · Session · Backend process

**Query processing**

Parser · Analyzer · Rewriter · Planner · Executor

**Shared memory**

Shared buffers · WAL buffers · Locks · Statistics

**Background processes**

WAL writer · Checkpointer · Autovacuum · Background writer

**Persistent storage**

Heap files · Indexes · WAL segments · Catalogs · Temporary files

The exact internal process architecture and execution details vary by PostgreSQL version and platform, but this is a useful general model.

## **6.2 Client-server architecture**

PostgreSQL uses a client-server architecture.

A client connects to a PostgreSQL server, authenticates, sends SQL statements, and receives responses.

Typical clients:

- `psql`.
- Python applications.
- Rust applications.
- Database GUI clients.
- BI tools.
- Framework database adapters.

Common communication:

```
Python Django Application
          |
          | PostgreSQL protocol
          v
PostgreSQL Server
          |
          v
Application Database
```

The server listens on a configured TCP port, traditionally `5432`, although deployment configurations can use other ports.

### **6.3 PostgreSQL connection lifecycle**

A conventional connection workflow:

1. Client opens a TCP connection.
2. Server handles the incoming connection.
3. Authentication negotiation occurs.
4. PostgreSQL creates or assigns the session backend.
5. Client sends a query.
6. Server parses, plans, and executes it.
7. Results are returned.
8. The session remains connected until closed or disconnected.

PostgreSQL commonly uses a process-per-connection architecture.

That means a large number of direct database connections introduces memory and process-management overhead.

This is one reason connection pooling is important.

### **6.4 Backend process**

A backend process handles a database session and executes its commands.

The process typically owns:

- Session-specific state.
- Query execution state.
- Local memory contexts.
- Transaction context.
- Temporary execution structures.

Multiple backend processes can operate simultaneously.

### **6.5 Shared memory**

PostgreSQL also uses shared memory for information that needs to be accessed by multiple server processes.

Important shared memory areas include:

- Shared buffers.
- WAL buffers.
- Lock-management structures.
- Transaction information.
- Shared statistics and other internal structures.

### **6.6 Shared buffers**

Shared buffers are PostgreSQL's internal cache for data pages.

When a query needs a page, PostgreSQL may:

1. Find it in shared buffers.
2. Read it from disk if it is not cached.
3. Store it in shared buffers.
4. Access the required records.

This reduces repeated physical disk access.

Important distinction: shared buffers are not the only cache involved. The operating system's filesystem cache also plays a substantial role.

### **6.7 Background processes**

Important PostgreSQL background processes include:

| Process                     | Purpose                                               |
| --------------------------- | ----------------------------------------------------- |
| Checkpointer                | Coordinates checkpoint processing.                    |
| Background writer           | Writes dirty shared-buffer pages progressively.       |
| WAL writer                  | Writes WAL data.                                      |
| Autovacuum launcher         | Coordinates autovacuum workers.                       |
| Autovacuum workers          | Perform vacuuming and statistics collection.          |
| Startup process             | Performs crash recovery and standby replay functions. |
| WAL sender                  | Sends WAL data to standbys or logical subscribers.    |
| WAL receiver                | Receives WAL data on a standby.                       |
| Logical replication workers | Execute logical replication tasks.                    |
| Archiver                    | Archives completed WAL segments when configured.      |

Not every installation has every process active at all times.

# **7. PostgreSQL query processing pipeline**

Understanding this pipeline is essential for SQL performance analysis.

When a client submits a query, PostgreSQL does not immediately execute the SQL text.

It transforms the query into internal representations and selects an execution plan.

## **7.1 The query lifecycle**

**SQL statement**

SELECT · INSERT · UPDATE · DELETE

**Parser**

Syntax checking and parse tree generation

**Parse analysis and transformation**

Name resolution · Type resolution · Semantic checking

**Query rewrite**

Views · Rules · Query transformations

**Planner / Optimizer**

Candidate plans · Join strategies · Index selection · Cost estimation

**Executor**

Scan · Filter · Join · Sort · Aggregate · Modify

**Result**

Rows · Command status · Errors

## **7.2 Parsing**

The parser checks SQL syntax and builds a parse tree.

Example:

```sql
SELECT transaction_id, amount
FROM transactions
WHERE status = 'SUCCESS';
```

At this stage, PostgreSQL identifies the statement's syntactic structure.

Invalid syntax produces a syntax error.

## **7.3 Parse analysis**

PostgreSQL resolves:

- Table references.
- Column names.
- Data types.
- Operators.
- Functions.
- Ambiguous identifiers.
- Expression semantics.

Example:

```sql
SELECT amount + '10'
FROM transactions;
```

The database must resolve how the string literal participates in the arithmetic expression.

## **7.4 Query rewriting**

The rewrite system can transform queries based on rules and view definitions.

For example, querying a view causes PostgreSQL to expand its underlying query structure.

## **7.5 Query planning and optimization**

The planner evaluates possible execution strategies.

For a join, it may consider:

- Nested loop join.
- Hash join.
- Merge join.

For table access, it may consider:

- Sequential scan.
- Index scan.
- Index-only scan.
- Bitmap heap scan.

It evaluates estimated costs based on:

- Table size.
- Available indexes.
- Statistics.
- Selectivity.
- Join relationships.
- Expected memory and I/O costs.

The selected plan is the planner's estimate of the cheapest suitable execution strategy, not a guarantee of the fastest measured result.

## **7.6 Query execution**

The executor runs the selected plan using execution nodes.

Each node performs part of the work.

Example:

```sql
SELECT *
FROM transactions
WHERE amount > 10000;
```

An execution plan might contain:

```sql
Seq Scan on transactions
  Filter: amount > 10000
```

The engine scans the relevant table pages and filters rows.

## **7.7 Why query understanding matters**

Two SQL statements that produce identical results can have substantially different performance.

Similarly, two identical SQL statements can perform differently as:

- Table sizes change.
- Data distribution changes.
- Indexes change.
- Statistics become stale.
- Cache state changes.
- PostgreSQL versions change.
- Configuration changes.

This is why query analysis is a continuing database-engineering responsibility.

# **8. PostgreSQL data types**

Essential technical reference

Choosing correct data types is one of the most important decisions in relational database design.

A database type determines:

- Which values are accepted.
- How data is represented and stored.
- Which operations are valid.
- Which comparison semantics apply.
- How values are indexed.
- How applications exchange data with the database.

PostgreSQL provides extensive built-in data types.

## **8.1 Numeric types**

| Type               | Description                                      | Typical application                            |
| ------------------ | ------------------------------------------------ | ---------------------------------------------- |
| `smallint`         | 2-byte signed integer                            | Small counters and enumerated numeric values.  |
| `integer` / `int`  | 4-byte signed integer                            | General identifiers and counters within range. |
| `bigint`           | 8-byte signed integer                            | Large identifiers and counters.                |
| `numeric`          | Exact decimal representation                     | Monetary and precision-sensitive calculations. |
| `decimal`          | Alias for numeric                                | Exact decimal representation.                  |
| `real`             | 4-byte floating point                            | Approximate scientific values.                 |
| `double precision` | 8-byte floating point                            | Approximate numerical computations.            |
| `smallserial`      | Auto-incrementing small integer convenience type | Small internal identifiers.                    |
| `serial`           | Auto-incrementing integer convenience type       | Traditional surrogate identifiers.             |
| `bigserial`        | Auto-incrementing big integer convenience type   | Large surrogate identifiers.                   |

### **8.1.1 Integer types**

PostgreSQL integer ranges:

| Type       | Storage | Range                           |
| ---------- | ------- | ------------------------------- |
| `smallint` | 2 bytes | -32,768 to 32,767               |
| `integer`  | 4 bytes | -2,147,483,648 to 2,147,483,647 |
| `bigint`   | 8 bytes | Approximately ±9.22 quintillion |

Example:

```sql
CREATE TABLE device_counters (
    device_id BIGINT PRIMARY KEY,
    transaction_count BIGINT NOT NULL DEFAULT 0
);
```

Use the smallest suitable type that satisfies the actual business and future growth constraints.

Do not select `bigint` for every column without considering storage, index size, and data-domain requirements.

### **8.1.2 Numeric and decimal**

For financial applications, `numeric` is particularly important.

```sql
CREATE TABLE account_balances (
    account_id BIGINT PRIMARY KEY,

    balance NUMERIC(20, 4) NOT NULL
);
```

`NUMERIC(20,4)` represents up to 20 significant decimal digits in total, with four digits after the decimal point.

Example:

```sql
INSERT INTO account_balances
VALUES (1, 123456.7890);
```

Advantages:

- Exact decimal representation for values within the defined precision.
- Configurable precision and scale.
- Suitable for decimal business calculations.

Trade-offs:

- More computationally expensive than ordinary machine integer arithmetic.
- Larger storage overhead in many cases.
- Requires a deliberate rounding policy.

### **8.1.3 Financial representation: integer minor units versus NUMERIC**

Two common designs:

**Integer minor units**

```sql
amount_minor_units BIGINT NOT NULL
```

Example:

```sql
USD 125.50 → 12550
```

Advantages:

- Straightforward exact integer arithmetic.
- Predictable storage.
- Convenient for payment protocol amounts with fixed currency scale.

Limitations:

- Currency exponents vary.
- Fractional calculations may require explicit rounding.
- The application must know the currency's scaling convention.

**NUMERIC**

```sql
amount NUMERIC(20, 4) NOT NULL
```

Advantages:

- Decimal arithmetic.
- Supports multiple precision requirements.
- Natural representation of fractional amounts.

Limitations:

- More expensive than fixed-width integer arithmetic.
- Requires carefully defined scale and rounding semantics.

For a multi-currency financial platform, select an explicit monetary model and store currency information alongside amounts.

### **8.1.4 Floating-point numbers**

```sql
temperature REAL;

measurement DOUBLE PRECISION;
```

Floating-point types are appropriate for approximate numerical values.

They are not generally suitable for exact monetary storage.

Example:

```sql
SELECT 0.1::double precision + 0.2::double precision;
```

Binary floating-point representation may introduce small precision differences.

### **8.1.5 Serial versus identity columns**

`serial` is a convenient historical construct that creates an integer column with a sequence-backed default.

```sql
CREATE TABLE users (
    user_id BIGSERIAL PRIMARY KEY
);
```

Modern PostgreSQL supports SQL-standard identity columns:

```sql
CREATE TABLE users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
);
```

Identity options:

```sql
GENERATED ALWAYS AS IDENTITY
```

and:

```sql
GENERATED BY DEFAULT AS IDENTITY
```

The distinction concerns whether an explicitly supplied value is permitted by default.

For new designs, identity columns are generally preferable to the legacy serial shorthand.

An identity column does not automatically enforce uniqueness; a `PRIMARY KEY` or `UNIQUE` constraint is still needed.

## **8.2 Character and text types**

| Type         | Purpose                                                  |
| ------------ | -------------------------------------------------------- |
| `char(n)`    | Fixed-length character field, blank-padded.              |
| `varchar(n)` | Variable-length string with a maximum character limit.   |
| `text`       | Variable-length text without a declared character limit. |

Example:

```sql
CREATE TABLE merchants (
    merchant_id BIGINT PRIMARY KEY,

    merchant_name VARCHAR(150) NOT NULL,

    description TEXT
);
```

### `char` **versus** `varchar` **versus** `text`

`char(n)` is not a general performance optimization.

For most application text, `text` or `varchar` is more practical.

Use bounded `varchar` when there is a meaningful domain limit, and use `CHECK` constraints where additional content validation is required.

## **8.3 Boolean**

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,

    active BOOLEAN NOT NULL DEFAULT TRUE
);
```

Possible values:

```sql
TRUE
FALSE
NULL
```

Remember that a Boolean column can represent three logical states when it allows `NULL`.

Do not use nullable Boolean fields unintentionally.

## **8.4 Date and time types**

| Type                  | Description                            |
| --------------------- | -------------------------------------- |
| `date`                | Calendar date.                         |
| `time`                | Time of day without timezone.          |
| `time with time zone` | Time of day with timezone information. |
| `timestamp`           | Timestamp without timezone.            |
| `timestamptz`         | Timestamp with time zone semantics.    |
| `interval`            | Duration or time interval.             |

### **Date**

```sql
CREATE TABLE holidays (
    holiday_date DATE PRIMARY KEY
);
```

### **Timestamp without timezone**

```sql
created_at TIMESTAMP NOT NULL;
```

Represents a calendar date and time without a timezone interpretation.

It does not identify an unambiguous global instant.

### **Timestamp with time zone**

```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP;
```

PostgreSQL normalizes the instant internally and renders it according to the session timezone.

Important distinction: PostgreSQL does not retain the original timezone identifier supplied with a `timestamptz` value.

For financial transaction systems, a useful convention is:

- Store transaction instants using `timestamptz`.
- Use UTC for application and storage conventions.
- Preserve the relevant business timezone separately where needed.
- Distinguish settlement dates from timestamps.
- Define idempotent and auditable event-time semantics.

### **Current time expressions**

```sql
SELECT CURRENT_DATE;

SELECT CURRENT_TIME;

SELECT CURRENT_TIMESTAMP;

SELECT NOW();

SELECT CLOCK_TIMESTAMP();
```

A subtle but important distinction:

- `CURRENT_TIMESTAMP` and `NOW()` represent the transaction start timestamp.
- `CLOCK_TIMESTAMP()` returns the actual current wall-clock time at the moment it is called.

This matters when measuring elapsed time inside a long-running transaction.

## **8.5 UUID**

UUID means Universally Unique Identifier.

PostgreSQL supports the `uuid` data type.

```sql
CREATE TABLE payment_requests (
    request_id UUID PRIMARY KEY,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Generate:

```sql
SELECT gen_random_uuid();
```

UUID is useful for:

- Distributed identifiers.
- Public resource identifiers.
- Globally unique record references.
- Cross-system correlation.

UUID versions have different generation characteristics.

Be deliberate about index locality, predictability, and identifier exposure.

PostgreSQL 18 also includes native UUIDv7 generation support; verify the precise function available in your target major version before depending on it. [PostgreSQL UUID documentation](https://www.postgresql.org/docs/18/datatype-uuid.html?utm_source=chatgpt.com).

## **8.6 Binary data**

PostgreSQL provides:

```
BYTEA
```

Example:

```sql
CREATE TABLE firmware_artifacts (
    artifact_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    firmware_data BYTEA NOT NULL
);
```

`BYTEA` stores binary strings.

Applications can store:

- Binary documents.
- Images.
- Protocol payloads.
- Encrypted blobs.
- Firmware data.

For very large file storage, external object storage with database metadata is often preferable to placing all file contents directly in the relational database.

## **8.7 JSON and JSONB**

PostgreSQL supports two JSON-related types:

```
JSON
JSONB
```

### **JSON**

- Stores JSON text representation.
- Preserves the original textual representation.
- Requires processing to inspect structured content.

### **JSONB**

- Stores a decomposed binary representation.
- Does not preserve formatting or object-key order.
- Supports more efficient structural querying.
- Supports specialized indexing.

Example:

```sql
CREATE TABLE device_events (
    event_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    payload JSONB NOT NULL
);
```

Insert:

```sql
INSERT INTO device_events(payload)
VALUES (
    '{
        "device_id": "VB90-001",
        "status": "ONLINE",
        "temperature": 32.5
    }'
);
```

Access fields:

```sql
SELECT payload ->> 'device_id'
FROM device_events;
```

Difference between operators:

| Operator | Result                                |
| -------- | ------------------------------------- |
| `->`     | JSON or JSONB value.                  |
| `->>`    | Text value.                           |
| `#>`     | Nested JSON/JSONB value using a path. |
| `#>>`    | Nested text value using a path.       |

Example:

```sql
SELECT payload -> 'temperature'
FROM device_events;
```

```sql
SELECT payload ->> 'temperature'
FROM device_events;
```

### **JSONB containment**

```sql
SELECT *
FROM device_events
WHERE payload @> '{"status": "ONLINE"}';
```

### **JSONB indexing**

```sql
CREATE INDEX idx_device_events_payload
ON device_events
USING GIN (payload);
```

JSONB is extremely useful for event metadata and flexible attributes, but frequently queried business fields should generally be modeled as ordinary columns where constraints and relational semantics are important.

## **8.8 Arrays**

PostgreSQL supports array types.

```sql
CREATE TABLE devices (
    device_id BIGINT PRIMARY KEY,

    supported_protocols TEXT[]
);
```

Insert:

```sql
INSERT INTO devices
VALUES (
    1,
    ARRAY['MQTT', 'HTTP', 'HTTPS']
);
```

Array operations:

```sql
SELECT *
FROM devices
WHERE 'MQTT' = ANY(supported_protocols);
```

Containment:

```sql
SELECT *
FROM devices
WHERE supported_protocols @> ARRAY['MQTT'];
```

GIN indexes can help with appropriate array queries.

However, arrays should not become a substitute for proper many-to-many relational modeling when their elements need independent identities, relationships, constraints, or frequent updates.

## **8.9 Range types**

Range types represent intervals.

Common built-in types:

- `int4range`
- `int8range`
- `numrange`
- `tsrange`
- `tstzrange`
- `daterange`

Example:

```sql
CREATE TABLE maintenance_windows (
    window_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    scheduled_period TSTZRANGE NOT NULL
);
```

Insert:

```sql
INSERT INTO maintenance_windows(scheduled_period)
VALUES (
    tstzrange(
        '2026-12-01 10:00+05:45',
        '2026-12-01 11:00+05:45',
        '[)'
    )
);
```

Range operators are useful for:

- Scheduling.
- Booking.
- Time-window matching.
- Temporal validity.
- Resource availability.

## **8.10 Enumerated types**

PostgreSQL supports user-defined enum types.

```sql
CREATE TYPE transaction_status AS ENUM (
    'PENDING',
    'AUTHORIZED',
    'SUCCESS',
    'FAILED',
    'REVERSED'
);
```

Use it:

```sql
CREATE TABLE transactions (
    transaction_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    status transaction_status NOT NULL
);
```

Advantages:

- Restricts accepted values.
- Provides a clear database-level domain.
- Supports named semantic values.

Limitations:

- Adding new values requires schema changes.
- Removing or reordering values is more complicated.
- Direct use in external APIs requires careful versioning.

For frequently changing workflow states, a reference table with explicit transition rules can offer more flexibility.

## **8.11 Domains**

A domain creates a reusable constrained type.

```sql
CREATE DOMAIN positive_amount AS BIGINT
CHECK (VALUE > 0);
```

Use:

```sql
CREATE TABLE transactions (
    transaction_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    amount positive_amount NOT NULL
);
```

Domains can improve consistency when multiple tables share the same validation rule.

## **8.12 Composite types**

PostgreSQL allows user-defined composite types.

```sql
CREATE TYPE address_type AS (
    street TEXT,
    city TEXT,
    postal_code TEXT
);
```

Use:

```sql
CREATE TABLE merchants (
    merchant_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    business_address address_type
);
```

Composite types are useful for structured database functionality, although ordinary relational tables are often more appropriate when individual attributes must be independently constrained and indexed.

# **9. Schemas, tables, and database organization**

PostgreSQL provides multiple levels of organization.

Conceptually:

```
PostgreSQL Cluster
    |
    +---- Database: payment_platform
    |         |
    |         +---- Schema: core
    |         |       |
    |         |       +---- merchants
    |         |       +---- terminals
    |         |       +---- transactions
    |         |
    |         +---- Schema: reporting
    |                 |
    |                 +---- daily_reports
    |
    +---- Database: analytics
              |
              +---- Schema: public
                      |
                      +---- model_features
```

## **9.1 Cluster**

A PostgreSQL cluster refers to the collection of databases and shared server-managed storage managed by a PostgreSQL server instance.

It should not be confused with a distributed PostgreSQL cluster in the general high-availability sense.

## **9.2 Database**

Create:

```sql
CREATE DATABASE payment_platform;
```

Connect:

```sql
\c payment_platform
```

Each database has separate catalogs and logical database contents, though it shares the same server instance and its cluster-wide resources.

## **9.3 Schema**

Schemas organize tables and other objects inside a database.

Create:

```sql
CREATE SCHEMA payment;
```

Use:

```sql
CREATE TABLE payment.transactions (
    transaction_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    amount BIGINT NOT NULL
);
```

Query:

```sql
SELECT *
FROM payment.transactions;
```

### **9.4 The public schema**

PostgreSQL databases commonly include a `public` schema.

Applications need not place all objects in `public`.

A deliberate schema organization helps separate responsibilities:

```
core
payment
merchant
terminal
audit
reporting
integration
```

Avoid creating a large number of schemas without a clear organizational or security purpose.

## **9.5 Search path**

PostgreSQL uses a search path to resolve unqualified object names.

Inspect:

```sql
SHOW search_path;
```

Set:

```sql
SET search_path TO payment, public;
```

For security-sensitive services, be cautious with writable schemas in the search path.

Schema resolution can affect which function or object a statement references.

Prefer schema-qualifying important application objects, especially in sensitive database code.

# **10. SQL DDL — Creating and modifying database structures**

DDL operations define database objects.

The most important operations include:

- `CREATE`
- `ALTER`
- `DROP`
- `TRUNCATE`

## **10.1 CREATE TABLE**

Example: merchant management.

```sql
CREATE TABLE merchants (
    merchant_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    merchant_code VARCHAR(50) NOT NULL UNIQUE,

    merchant_name VARCHAR(150) NOT NULL,

    email VARCHAR(254),

    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### **10.2 CREATE TABLE with constraints**

```sql
CREATE TABLE terminals (
    terminal_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    merchant_id BIGINT NOT NULL,

    serial_number VARCHAR(100) NOT NULL UNIQUE,

    terminal_model VARCHAR(50) NOT NULL,

    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_terminal_merchant
        FOREIGN KEY (merchant_id)
        REFERENCES merchants(merchant_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_terminal_status
        CHECK (
            status IN (
                'ACTIVE',
                'INACTIVE',
                'SUSPENDED',
                'RETIRED'
            )
        )
);
```

### **10.3 ALTER TABLE**

Add a column:

```sql
ALTER TABLE merchants
ADD COLUMN phone_number VARCHAR(30);
```

Change a column type:

```sql
ALTER TABLE merchants
ALTER COLUMN merchant_name TYPE VARCHAR(200);
```

Change a default:

```sql
ALTER TABLE merchants
ALTER COLUMN status SET DEFAULT 'PENDING';
```

Drop a default:

```sql
ALTER TABLE merchants
ALTER COLUMN status DROP DEFAULT;
```

Set not null:

```sql
ALTER TABLE merchants
ALTER COLUMN merchant_name SET NOT NULL;
```

Drop a column:

```sql
ALTER TABLE merchants
DROP COLUMN phone_number;
```

Change a constraint:

```sql
ALTER TABLE merchants
ADD CONSTRAINT chk_merchant_name
CHECK (length(trim(merchant_name)) > 0);
```

### **10.4 DROP**

```sql
DROP TABLE terminals;
```

With dependent objects:

```sql
DROP TABLE merchants CASCADE;
```

`CASCADE` can remove dependent objects. Use it very carefully, especially in production.

### **10.5 TRUNCATE**

```sql
TRUNCATE TABLE transactions;
```

This removes all rows using a table-level operation rather than a row-by-row `DELETE` workflow.

Other options:

```sql
TRUNCATE TABLE transactions
RESTART IDENTITY;
```

```sql
TRUNCATE TABLE transactions
CASCADE;
```

`TRUNCATE` has locking and referential-integrity implications. It is not a substitute for a carefully controlled production data-deletion process.

## **10.6 Temporary tables**

```sql
CREATE TEMP TABLE transaction_batch (
    transaction_id BIGINT,
    amount BIGINT
);
```

Temporary tables exist within the session and are generally dropped automatically at session end.

They are useful for:

- Intermediate calculations.
- Data transformations.
- Bulk processing.
- Staging workflows.

## **10.7 Unlogged tables**

```sql
CREATE UNLOGGED TABLE staging_events (
    event_id BIGINT,
    payload JSONB
);
```

Unlogged tables reduce WAL overhead for certain workloads.

They are not crash-safe in the same manner as logged tables and are not replicated through normal physical or logical replication behavior as ordinary logged data.

Use them only for reconstructable or disposable data where the durability trade-off is understood.

# **11. SQL DML — Working with records**

## **11.1 INSERT**

```sql
INSERT INTO merchants (
    merchant_code,
    merchant_name,
    status
)
VALUES (
    'MERCHANT-001',
    'Example Store',
    'ACTIVE'
);
```

### **Insert multiple rows**

```sql
INSERT INTO merchants (
    merchant_code,
    merchant_name
)
VALUES
    ('M001', 'Merchant One'),
    ('M002', 'Merchant Two'),
    ('M003', 'Merchant Three');
```

### **Returning inserted records**

```sql
INSERT INTO merchants (
    merchant_code,
    merchant_name
)
VALUES (
    'M004',
    'Merchant Four'
)
RETURNING merchant_id, merchant_code;
```

`RETURNING` is particularly useful for retrieving generated identifiers without a separate query.

## **11.2 UPDATE**

```sql
UPDATE merchants
SET status = 'SUSPENDED'
WHERE merchant_id = 1;
```

Update multiple fields:

```sql
UPDATE merchants
SET
    status = 'ACTIVE',
    merchant_name = 'Updated Store'
WHERE merchant_id = 1;
```

Return modified data:

```sql
UPDATE merchants
SET status = 'ACTIVE'
WHERE merchant_id = 1
RETURNING *;
```

**Critical practice:** Carefully check the `WHERE` condition before executing production updates.

An update without a filter affects every row.

## **11.3 DELETE**

```sql
DELETE FROM merchants
WHERE merchant_id = 1;
```

Return deleted rows:

```sql
DELETE FROM merchants
WHERE merchant_id = 1
RETURNING *;
```

Consider foreign keys and deletion policies before deleting parent entities.

## **11.4 UPSERT**

PostgreSQL supports conflict-aware inserts.

```sql
INSERT INTO merchants (
    merchant_code,
    merchant_name
)
VALUES (
    'M001',
    'Updated Merchant'
)
ON CONFLICT (merchant_code)
DO UPDATE
SET merchant_name = EXCLUDED.merchant_name;
```

`EXCLUDED` refers to the proposed row that could not be inserted because of a conflict.

Alternative:

```sql
INSERT INTO merchants (
    merchant_code,
    merchant_name
)
VALUES (
    'M002',
    'New Merchant'
)
ON CONFLICT (merchant_code)
DO NOTHING;
```

UPSERT is useful for:

- Import pipelines.
- Synchronization.
- Idempotent data insertion.
- Device registration.
- Controlled update workflows.

However, UPSERT does not automatically implement a complete business idempotency mechanism. Financial operations still need appropriate unique keys, lifecycle tracking, and transaction semantics.

## **11.5 MERGE**

PostgreSQL supports SQL `MERGE`.

```sql
MERGE INTO merchants AS target
USING merchant_staging AS source
ON target.merchant_code = source.merchant_code

WHEN MATCHED THEN
    UPDATE SET
        merchant_name = source.merchant_name

WHEN NOT MATCHED THEN
    INSERT (
        merchant_code,
        merchant_name
    )
    VALUES (
        source.merchant_code,
        source.merchant_name
    );
```

`MERGE` is helpful for set-based synchronization and data integration.

Understand its concurrency and uniqueness constraints rather than assuming it replaces every use of `INSERT ... ON CONFLICT`.

# **12. SQL SELECT — Querying data**

`SELECT` is one of the most frequently used SQL commands.

A query may contain:

```sql
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
LIMIT
OFFSET;
```

Conceptually, the logical processing order differs from the textual order.

An important simplified logical sequence is:

```
FROM / JOIN
      |
WHERE
      |
GROUP BY
      |
HAVING
      |
SELECT
      |
DISTINCT
      |
ORDER BY
      |
LIMIT / OFFSET
```

Actual PostgreSQL execution is planned and optimized, so the physical execution order does not need to follow this sequence.

## **12.1 Basic SELECT**

```sql
SELECT *
FROM transactions;
```

Explicit columns:

```sql
SELECT
    transaction_id,
    amount,
    status
FROM transactions;
```

Prefer explicit columns in production queries rather than `SELECT *`.

Benefits:

- Reduced unnecessary data transfer.
- More predictable interfaces.
- Easier schema evolution.
- Better readability.

## **12.2 WHERE**

```sql
SELECT *
FROM transactions
WHERE status = 'SUCCESS';
```

Multiple conditions:

```sql
SELECT *
FROM transactions
WHERE status = 'SUCCESS'
  AND amount > 10000;
```

### **12.3 Comparison operators**

```
=
<>
!=
>
<
>=
<=
```

### **12.4 BETWEEN**

```sql
SELECT *
FROM transactions
WHERE amount BETWEEN 1000 AND 10000;
```

`BETWEEN` includes both boundaries.

For time filtering, half-open ranges are frequently preferable:

```sql
SELECT *
FROM transactions
WHERE created_at >= TIMESTAMPTZ '2026-11-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2026-12-01 00:00:00+00';
```

This avoids ambiguity at adjacent reporting boundaries.

### **12.5 IN**

```sql
SELECT *
FROM transactions
WHERE status IN (
    'SUCCESS',
    'AUTHORIZED'
);
```

### **12.6 LIKE and ILIKE**

```sql
SELECT *
FROM merchants
WHERE merchant_name LIKE 'Example%';
```

`ILIKE` performs case-insensitive pattern matching under PostgreSQL's locale/collation behavior.

```sql
SELECT *
FROM merchants
WHERE merchant_name ILIKE '%store%';
```

For advanced linguistic or similarity search, PostgreSQL offers full-text search and the `pg_trgm` extension.

### **12.7 NULL handling**

SQL `NULL` represents missing or unknown information.

Do not use:

```sql
WHERE email = NULL;
```

Use:

```sql
WHERE email IS NULL;
```

Or:

```sql
WHERE email IS NOT NULL;
```

SQL uses three-valued logic:

- TRUE
- FALSE
- UNKNOWN

For example:

```sql
SELECT NULL = NULL;
```

The result is unknown, not true.

### **12.8 COALESCE**

Return the first non-null expression:

```sql
SELECT
    merchant_name,
    COALESCE(email, 'Not supplied') AS contact_email
FROM merchants;
```

### **12.9 NULLIF**

Return `NULL` when two expressions are equal.

```sql
SELECT
    amount / NULLIF(quantity, 0)
FROM transaction_items;
```

This helps avoid division by zero.

### **12.10 DISTINCT**

```sql
SELECT DISTINCT status
FROM transactions;
```

Retrieve unique combinations:

```sql
SELECT DISTINCT merchant_id, status
FROM transactions;
```

## **12.11 ORDER BY**

```sql
SELECT *
FROM transactions
ORDER BY created_at DESC;
```

Multiple sort keys:

```sql
SELECT *
FROM transactions
ORDER BY status ASC, created_at DESC;
```

## **12.12 LIMIT and OFFSET**

```sql
SELECT *
FROM transactions
ORDER BY created_at DESC
LIMIT 20;
```

Offset:

```sql
SELECT *
FROM transactions
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;
```

For deep pagination, large offsets can become expensive.

A keyset pagination approach is often more efficient.

Example:

```sql
SELECT *
FROM transactions
WHERE created_at < TIMESTAMPTZ '2026-11-19 10:00:00+00'
ORDER BY created_at DESC
LIMIT 20;
```

For reliable pagination, include a unique tie-breaker such as the primary key:

```sql
SELECT *
FROM transactions
WHERE (created_at, transaction_id)
    < (
        TIMESTAMPTZ '2026-11-19 10:00:00+00',
        10000
    )
ORDER BY created_at DESC, transaction_id DESC
LIMIT 20;
```

A matching composite index can support this pattern effectively.

# **13. Aggregate functions and grouping**

Aggregate functions compute values from collections of rows.

Important functions:

| Function       | Purpose                         |
| -------------- | ------------------------------- |
| `COUNT()`      | Count rows or non-null values.  |
| `SUM()`        | Sum values.                     |
| `AVG()`        | Average.                        |
| `MIN()`        | Minimum.                        |
| `MAX()`        | Maximum.                        |
| `STRING_AGG()` | Concatenate values into text.   |
| `ARRAY_AGG()`  | Aggregate values into an array. |
| `JSON_AGG()`   | Aggregate values into JSON.     |
| `JSONB_AGG()`  | Aggregate values into JSONB.    |
| `BOOL_AND()`   | Logical AND aggregation.        |
| `BOOL_OR()`    | Logical OR aggregation.         |
| `STDDEV()`     | Standard deviation.             |
| `VARIANCE()`   | Variance.                       |

## **13.1 Basic aggregates**

```sql
SELECT
    COUNT(*) AS total_transactions,
    SUM(amount) AS total_amount,
    AVG(amount) AS average_amount,
    MIN(amount) AS minimum_amount,
    MAX(amount) AS maximum_amount
FROM transactions;
```

### **COUNT distinctions**

```sql
COUNT(*)
```

Counts rows.

```sql
COUNT(email)
```

Counts non-null email values.

```sql
COUNT(DISTINCT merchant_id)
```

Counts unique non-null merchant identifiers.

## **13.2 GROUP BY**

```sql
SELECT
    status,
    COUNT(*) AS total
FROM transactions
GROUP BY status;
```

This calculates transaction counts per status.

### **13.3 Multiple grouping columns**

```sql
SELECT
    merchant_id,
    status,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY merchant_id, status;
```

### **13.4 HAVING**

`WHERE` filters rows before aggregation.

`HAVING` filters aggregated groups.

```sql
SELECT
    merchant_id,
    SUM(amount) AS total_amount
FROM transactions
GROUP BY merchant_id
HAVING SUM(amount) > 100000;
```

## **13.5 Conditional aggregation**

```sql
SELECT
    merchant_id,

    COUNT(*) AS total,

    COUNT(*) FILTER (
        WHERE status = 'SUCCESS'
    ) AS successful,

    COUNT(*) FILTER (
        WHERE status = 'FAILED'
    ) AS failed,

    SUM(amount) FILTER (
        WHERE status = 'SUCCESS'
    ) AS successful_amount

FROM transactions
GROUP BY merchant_id;
```

This is very useful for financial reporting dashboards.

## **13.6 GROUPING SETS**

PostgreSQL supports multiple grouping granularities in one query.

```sql
SELECT
    merchant_id,
    status,
    SUM(amount)
FROM transactions
GROUP BY GROUPING SETS (
    (merchant_id, status),
    (merchant_id),
    (status),
    ()
);
```

Other grouping facilities include:

- `ROLLUP`
- `CUBE`
- `GROUPING()`

These are useful for multidimensional reports.

# **14. Joins and relationships**

Essential concept

Joins combine related rows across tables.

Suppose we have:

**merchants**

| merchant_id | merchant_name |
| ----------- | ------------- |
| 1           | Store A       |
| 2           | Store B       |
| 3           | Store C       |

**transactions**

| transaction_id | merchant_id | amount |
| -------------- | ----------- | ------ |
| 1001           | 1           | 1000   |
| 1002           | 1           | 2000   |
| 1003           | 2           | 3000   |

## **14.1 INNER JOIN**

Returns matching records from both relations.

```sql
SELECT
    m.merchant_name,
    t.transaction_id,
    t.amount
FROM merchants m
INNER JOIN transactions t
    ON m.merchant_id = t.merchant_id;
```

Merchant C does not appear because it has no matching transactions.

## **14.2 LEFT JOIN**

Returns all left-table records and matching right-table records.

```sql
SELECT
    m.merchant_name,
    t.transaction_id,
    t.amount
FROM merchants m
LEFT JOIN transactions t
    ON m.merchant_id = t.merchant_id;
```

Store C is included with `NULL` transaction values.

## **14.3 RIGHT JOIN**

Returns all right-table records and matching left-table records.

```sql
SELECT *
FROM merchants m
RIGHT JOIN transactions t
    ON m.merchant_id = t.merchant_id;
```

RIGHT JOIN is often expressible more clearly by reversing the table order and using LEFT JOIN.

## **14.4 FULL OUTER JOIN**

Returns matched and unmatched rows from both sides.

```sql
SELECT *
FROM merchants m
FULL OUTER JOIN transactions t
    ON m.merchant_id = t.merchant_id;
```

## **14.5 CROSS JOIN**

Returns the Cartesian product.

```sql
SELECT *
FROM merchants
CROSS JOIN currency_codes;
```

Use it intentionally because the row count can grow rapidly.

## **14.6 SELF JOIN**

A table can be joined to itself.

Example: employee-manager relationships.

```sql
SELECT
    employee.name,
    manager.name AS manager_name
FROM employees employee
LEFT JOIN employees manager
    ON employee.manager_id = manager.employee_id;
```

## **14.7 LATERAL JOIN**

A `LATERAL` subquery can reference columns from preceding `FROM` items.

Example: retrieve the latest transaction for each merchant.

```sql
SELECT
    m.merchant_id,
    m.merchant_name,
    latest.transaction_id,
    latest.created_at
FROM merchants m

LEFT JOIN LATERAL (
    SELECT
        t.transaction_id,
        t.created_at
    FROM transactions t
    WHERE t.merchant_id = m.merchant_id
    ORDER BY t.created_at DESC
    LIMIT 1
) latest ON TRUE;
```

A suitable index on `(merchant_id, created_at)` can make this pattern efficient.

## **14.8 EXISTS and NOT EXISTS**

Check whether matching records exist.

```sql
SELECT *
FROM merchants m
WHERE EXISTS (
    SELECT 1
    FROM transactions t
    WHERE t.merchant_id = m.merchant_id
);
```

Find merchants without transactions:

```sql
SELECT *
FROM merchants m
WHERE NOT EXISTS (
    SELECT 1
    FROM transactions t
    WHERE t.merchant_id = m.merchant_id
);
```

`EXISTS` is often clearer than joining and then eliminating duplicate rows when the actual requirement is only an existence test.

## **14.9 Join algorithm fundamentals**

PostgreSQL can choose different join algorithms.

| Join algorithm | Characteristics                                                   | Common conditions                                |
| -------------- | ----------------------------------------------------------------- | ------------------------------------------------ |
| Nested Loop    | For each outer row, searches matching inner rows.                 | Small outer input or selective indexed lookup.   |
| Hash Join      | Builds a hash table from one input and probes it using the other. | Equality joins and suitable memory availability. |
| Merge Join     | Reads two suitably ordered inputs and merges matching keys.       | Sorted inputs and compatible join conditions.    |

The SQL syntax does not directly dictate which physical algorithm is used.

The optimizer selects a plan based on estimated costs and available information.

# **15. Subqueries, CTEs, and advanced query construction**

## **15.1 Subqueries**

A subquery is a query nested inside another query.

Example:

```sql
SELECT *
FROM transactions
WHERE amount > (
    SELECT AVG(amount)
    FROM transactions
);
```

This returns transactions whose amount exceeds the overall average.

## **15.2 Scalar subqueries**

A scalar subquery returns one column and at most one row.

```sql
SELECT
    transaction_id,
    amount,
    (SELECT AVG(amount) FROM transactions) AS average_amount
FROM transactions;
```

A scalar subquery returning multiple rows causes an error.

## **15.3 Correlated subqueries**

A correlated subquery refers to columns from the outer query.

```sql
SELECT *
FROM merchants m
WHERE (
    SELECT COUNT(*)
    FROM transactions t
    WHERE t.merchant_id = m.merchant_id
) > 10;
```

The subquery depends on each outer merchant row, though the optimizer may transform the query into another execution strategy.

## **15.4 Common Table Expressions (CTEs)**

CTEs are introduced through `WITH`.

```sql
WITH successful_transactions AS (
    SELECT *
    FROM transactions
    WHERE status = 'SUCCESS'
)

SELECT
    merchant_id,
    SUM(amount)
FROM successful_transactions
GROUP BY merchant_id;
```

CTEs provide named intermediate query expressions.

They improve readability in complex SQL.

## **15.5 Multiple CTEs**

```sql
WITH successful AS (
    SELECT *
    FROM transactions
    WHERE status = 'SUCCESS'
),

merchant_totals AS (
    SELECT
        merchant_id,
        SUM(amount) AS total_amount
    FROM successful
    GROUP BY merchant_id
)

SELECT *
FROM merchant_totals
WHERE total_amount > 100000;
```

## **15.6 Recursive CTEs**

Recursive CTEs allow querying hierarchical structures.

Example: merchant organizational hierarchy.

```sql
WITH RECURSIVE merchant_tree AS (

    SELECT
        merchant_id,
        parent_merchant_id,
        merchant_name,
        1 AS depth
    FROM merchants
    WHERE parent_merchant_id IS NULL

    UNION ALL

    SELECT
        m.merchant_id,
        m.parent_merchant_id,
        m.merchant_name,
        mt.depth + 1
    FROM merchants m
    JOIN merchant_tree mt
        ON m.parent_merchant_id = mt.merchant_id
)

SELECT *
FROM merchant_tree
ORDER BY depth, merchant_id;
```

Potentially cyclic hierarchies require cycle detection or other defensive handling.

## **15.7 Data-modifying CTEs**

PostgreSQL supports data-modifying statements inside `WITH`.

```sql
WITH updated AS (
    UPDATE merchants
    SET status = 'SUSPENDED'
    WHERE merchant_id = 1
    RETURNING merchant_id, status
)

SELECT *
FROM updated;
```

This is useful for composing controlled data operations.

Understand that data-modifying CTEs have transaction and execution semantics of their own; they are not simply procedural scripts executed sequentially in textual order.

## **15.8 Window functions**

Advanced SQL

Window functions perform calculations across related rows without collapsing the individual rows into one grouped result.

This makes them particularly useful for transaction history, ranking, reconciliation, and reporting.

### **Basic syntax**

```sql
function_name()
OVER (
    PARTITION BY ...
    ORDER BY ...
)
```

### **Ranking functions**

| Function       | Purpose                          |
| -------------- | -------------------------------- |
| `ROW_NUMBER()` | Unique sequential position.      |
| `RANK()`       | Ranking with gaps after ties.    |
| `DENSE_RANK()` | Ranking without gaps after ties. |
| `NTILE(n)`     | Divide ordered rows into groups. |

Example:

```sql
SELECT
    merchant_id,
    transaction_id,
    amount,

    ROW_NUMBER() OVER (
        PARTITION BY merchant_id
        ORDER BY amount DESC
    ) AS transaction_rank

FROM transactions;
```

### **Running totals**

```sql
SELECT
    transaction_id,
    created_at,
    amount,

    SUM(amount) OVER (
        ORDER BY created_at, transaction_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total

FROM transactions;
```

### **Moving averages**

```sql
SELECT
    transaction_id,
    amount,

    AVG(amount) OVER (
        ORDER BY created_at
        ROWS BETWEEN 4 PRECEDING AND CURRENT ROW
    ) AS moving_average

FROM transactions;
```

### **LAG and LEAD**

Retrieve previous or next row values:

```sql
SELECT
    transaction_id,
    amount,

    LAG(amount) OVER (
        ORDER BY created_at, transaction_id
    ) AS previous_amount,

    LEAD(amount) OVER (
        ORDER BY created_at, transaction_id
    ) AS next_amount

FROM transactions;
```

Applications:

- Transaction sequence analysis.
- Financial trend analysis.
- Event comparison.
- Time-series calculations.
- Device telemetry.
- Reconciliation.

### **FIRST_VALUE and LAST_VALUE**

```sql
SELECT
    merchant_id,
    transaction_id,
    created_at,

    FIRST_VALUE(transaction_id) OVER (
        PARTITION BY merchant_id
        ORDER BY created_at
    ) AS first_transaction

FROM transactions;
```

Be aware that window frame defaults can affect `LAST_VALUE()` behavior. Define the intended frame explicitly when necessary.

### **Window functions versus GROUP BY**

| GROUP BY                            | Window functions                              |
| ----------------------------------- | --------------------------------------------- |
| Collapses rows into groups.         | Preserves individual rows.                    |
| Returns aggregate result per group. | Computes values over a window.                |
| Good for summary reports.           | Good for rankings, sequences, running totals. |

# **16. Data integrity and database constraints**

Constraints are central to reliable database design.

They protect data regardless of whether changes originate from Python, Rust, SQL clients, background workers, or external integrations.

## **16.1 NOT NULL**

```sql
CREATE TABLE merchants (
    merchant_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    merchant_name TEXT NOT NULL
);
```

Ensures a value must be supplied.

## **16.2 UNIQUE**

```sql
CREATE TABLE terminals (
    terminal_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    serial_number VARCHAR(100) UNIQUE NOT NULL
);
```

Ensures duplicate non-null values are not accepted under the constraint's uniqueness rules.

PostgreSQL normally permits multiple NULL values in a unique constraint because NULLs are distinct by default for uniqueness purposes. PostgreSQL also supports `NULLS NOT DISTINCT` for use cases that require NULL values to participate in uniqueness as equal values.

## **16.3 PRIMARY KEY**

```sql
CREATE TABLE merchants (
    merchant_id BIGINT PRIMARY KEY
);
```

A primary key provides uniqueness and non-null requirements.

A table can have only one primary-key constraint, but that key can contain multiple columns.

## **16.4 FOREIGN KEY**

```sql
CREATE TABLE terminals (
    terminal_id BIGINT PRIMARY KEY,

    merchant_id BIGINT NOT NULL,

    FOREIGN KEY (merchant_id)
        REFERENCES merchants(merchant_id)
);
```

A foreign key enforces referential integrity.

### **16.5 Foreign-key actions**

| Action        | Meaning                                                                  |
| ------------- | ------------------------------------------------------------------------ |
| `NO ACTION`   | Rejects the change if the constraint remains violated at its check time. |
| `RESTRICT`    | Prevents the referenced change when dependent rows exist.                |
| `CASCADE`     | Propagates the deletion or update to dependent records.                  |
| `SET NULL`    | Sets the referencing columns to NULL.                                    |
| `SET DEFAULT` | Sets referencing columns to their defaults.                              |

Example:

```sql
FOREIGN KEY (merchant_id)
REFERENCES merchants(merchant_id)
ON DELETE RESTRICT
```

For financial records, cascading deletion is usually inappropriate. Preserve historical transactions and use controlled status or archival workflows instead.

### **16.6 CHECK**

```sql
CREATE TABLE transactions (
    transaction_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    amount BIGINT NOT NULL,

    CONSTRAINT chk_positive_amount
        CHECK (amount > 0)
);
```

A check constraint rejects rows for which its expression evaluates to false. A NULL result does not itself violate a CHECK constraint, so use `NOT NULL` when the field is mandatory.

### **16.7 Composite unique constraints**

```sql
CREATE TABLE terminal_subscriptions (
    terminal_id BIGINT NOT NULL,
    topic VARCHAR(200) NOT NULL,

    CONSTRAINT unique_terminal_topic
        UNIQUE (terminal_id, topic)
);
```

Useful for preventing duplicate relationships.

### **16.8 Exclusion constraints**

PostgreSQL supports exclusion constraints for rules involving operators and potentially overlapping values.

Example concept: prevent overlapping maintenance windows for the same device.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE device_maintenance (
    maintenance_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    device_id BIGINT NOT NULL,

    maintenance_period TSTZRANGE NOT NULL,

    EXCLUDE USING GIST (
        device_id WITH =,
        maintenance_period WITH &&
    )
);
```

This combines equality on the device identifier with range-overlap checking.

It is useful for reservations and scheduling systems.

## **16.9 Deferrable constraints**

PostgreSQL supports constraints that can be checked at transaction commit rather than immediately after each statement, where the constraint type permits it.

```sql
CONSTRAINT fk_terminal_merchant
FOREIGN KEY (merchant_id)
REFERENCES merchants(merchant_id)
DEFERRABLE INITIALLY DEFERRED
```

This can help when a valid final transaction state temporarily violates relationships during a multi-statement operation.

Use deferral selectively. It makes transaction behavior more complex.

## **16.10 Constraint naming conventions**

Use descriptive names:

```
pk_merchants
fk_terminals_merchants
uq_merchants_merchant_code
chk_transactions_positive_amount
ex_device_maintenance_overlap
```

Consistency improves maintainability and troubleshooting.

# **17. Database normalization and relational design**

Essential database engineering

Database normalization is the process of organizing relational data to reduce redundancy, prevent anomalies, and maintain data integrity.

A well-normalized database separates distinct entities and represents their relationships explicitly.

## **17.1 Why normalization matters**

Consider an unnormalized transaction table:

| transaction_id | merchant_name | merchant_email | terminal_serial | amount |
| -------------- | ------------- | -------------- | --------------- | ------ |
| 1001           | Store A       | a\@example.com | VB90-01         | 1000   |
| 1002           | Store A       | a\@example.com | VB90-02         | 2000   |
| 1003           | Store B       | b\@example.com | VB90-03         | 1500   |

Merchant information is repeated.

This causes several potential problems.

**Update anomaly**

Changing the merchant email requires updating multiple transaction records.

**Insertion anomaly**

A merchant cannot easily be registered without creating an unrelated transaction.

**Deletion anomaly**

Deleting the last transaction associated with a merchant might accidentally remove the only copy of its details.

Normalization addresses these structural problems.

## **17.2 First Normal Form (1NF)**

A relation is in First Normal Form when its attributes contain values according to the intended atomic domain and it does not represent repeating groups through nested sets of independently addressable values.

Poor design:

| merchant_id | phone_numbers          |
| ----------- | ---------------------- |
| 1           | 9811111111, 9822222222 |

A normalized alternative:

**merchants**

| merchant_id | merchant_name |
| ----------- | ------------- |
| 1           | Store A       |

**merchant_phone_numbers**

| merchant_id | phone_number |
| ----------- | ------------ |
| 1           | 9811111111   |
| 1           | 9822222222   |

SQL:

```sql
CREATE TABLE merchant_phone_numbers (
    merchant_id BIGINT NOT NULL
        REFERENCES merchants(merchant_id),

    phone_number VARCHAR(30) NOT NULL,

    PRIMARY KEY (
        merchant_id,
        phone_number
    )
);
```

PostgreSQL supports arrays and JSONB, but using these does not automatically make a design unnormalized. The important question is whether the contained values need independent relational identity, constraints, querying, and relationships.

## **17.3 Second Normal Form (2NF)**

A relation is in 2NF when it is in 1NF and every non-prime attribute is fully functionally dependent on each candidate key, with no partial dependency on a proper subset of a composite candidate key.

Consider:

```
transaction_items
-----------------
transaction_id
product_id
product_name
quantity
unit_price
```

Suppose the primary key is:

```sql
(transaction_id, product_id)
```

If `product_name` depends only on `product_id`, it is partially dependent on the composite key.

Separate the entities:

```
products
--------
product_id
product_name
```

```
transaction_items
-----------------
transaction_id
product_id
quantity
unit_price
```

## **17.4 Third Normal Form (3NF)**

A relation is in 3NF when it is in 2NF and non-key attributes satisfy the required dependency conditions without inappropriate transitive dependencies on candidate keys.

Consider:

```
merchants
---------
merchant_id
merchant_name
district_id
district_name
```

If:

```
merchant_id → district_id
district_id → district_name
```

Then `district_name` is transitively dependent on `merchant_id`.

Separate the district:

```sql
CREATE TABLE districts (
    district_id BIGINT PRIMARY KEY,
    district_name VARCHAR(100) NOT NULL
);
```

```sql
CREATE TABLE merchants (
    merchant_id BIGINT PRIMARY KEY,
    merchant_name VARCHAR(150) NOT NULL,
    district_id BIGINT NOT NULL
        REFERENCES districts(district_id)
);
```

## **17.5 Boyce-Codd Normal Form (BCNF)**

BCNF is a stronger form of 3NF.

A relation satisfies BCNF when every non-trivial functional dependency has a determinant that is a superkey.

BCNF addresses some dependency anomalies that can remain in 3NF designs.

## **17.6 Fourth and Fifth Normal Forms**

Advanced normalization includes:

**Fourth Normal Form (4NF)**

Addresses non-trivial multivalued dependencies.

**Fifth Normal Form (5NF)**

Addresses join dependencies and decompositions where reconstruction requires multiple relations.

These are important relational theory concepts, but most everyday transactional applications focus primarily on 1NF through 3NF and, where warranted, BCNF.

## **17.7 Practical normalization strategy**

For a conventional transaction platform:

- Merchants belong in a merchant table.
- Terminals belong in a terminal table.
- Transactions belong in a transaction table.
- Transaction items belong in a transaction-item table.
- Users belong in a user table.
- Roles and permissions belong in appropriate access-control structures.
- Currency information belongs in an appropriately modeled currency reference.
- Audit events belong in a separate event or audit structure.

A typical relationship model:

```
Merchant
   |
   +----< Terminals
   |
   +----< Transactions
                 |
                 +----< Transaction Items

User
   |
   +----< User Roles
                 |
                 +----> Roles
```

## **17.8 Denormalization**

Denormalization deliberately introduces redundancy to improve certain access patterns.

Examples:

- Precomputed reporting totals.
- Cached merchant display names in event snapshots.
- Materialized views.
- Summary tables.
- Data warehouse fact tables.

Denormalization requires explicit maintenance and consistency strategies.

For example, a transaction record may preserve the merchant name as it appeared at transaction time for audit purposes. This is intentional historical snapshotting, not necessarily bad database design.

**Best practice:** Normalize operational source-of-truth data first. Denormalize specific read models when measurement demonstrates a need.

# **18. Relationships and entity modeling**

Database design should begin with the business domain, not with SQL table creation.

## **18.1 Entity**

An entity is a distinct business object represented in the database.

Examples:

- Merchant.
- Terminal.
- User.
- Transaction.
- Account.
- Currency.
- Settlement.
- Acquirer.
- Device.
- Payment request.

## **18.2 Entity Relationship Diagram (ERD)**

An ERD represents:

- Entities.
- Attributes.
- Keys.
- Relationships.
- Cardinalities.
- Optionality.

![](./assets/er_diagram.jpg)

## **18.3 One-to-one relationship**

One row in one table relates to at most one row in another.

Example:

```
User 1 -------- 1 UserProfile
```

SQL:

```sql
CREATE TABLE user_profiles (
    user_id BIGINT PRIMARY KEY
        REFERENCES users(user_id),

    bio TEXT
);
```

Using the foreign key as the primary key enforces at most one profile per user.

## **18.4 One-to-many relationship**

One merchant can have multiple terminals.

```
Merchant 1 -------- N Terminals
```

The foreign key belongs on the many side:

```sql
CREATE TABLE terminals (
    terminal_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    merchant_id BIGINT NOT NULL
        REFERENCES merchants(merchant_id)
);
```

## **18.5 Many-to-many relationship**

A user can have multiple roles, and one role can be assigned to many users.

```
Users N -------- N Roles
```

Represent this through an association table:

```sql
CREATE TABLE user_roles (
    user_id BIGINT NOT NULL
        REFERENCES users(user_id),

    role_id BIGINT NOT NULL
        REFERENCES roles(role_id),

    assigned_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (user_id, role_id)
);
```

## **18.6 Cardinality**

Common forms:

- One-to-one.
- One-to-many.
- Many-to-many.
- Zero-or-one.
- Zero-or-many.
- Exactly-one-or-many.

Cardinality describes how entities relate. Optionality describes whether a relationship is required.

## **18.7 Surrogate versus natural keys**

**Surrogate key**

An artificial identifier such as a generated `BIGINT` or UUID.

**Natural key**

An identifier that already has business meaning, such as a government-issued code or established merchant code.

Comparison:

| Consideration | Surrogate                                                | Natural                                                   |
| ------------- | -------------------------------------------------------- | --------------------------------------------------------- |
| Stability     | Often easier to preserve                                 | Can change with business requirements                     |
| Meaning       | Little inherent business meaning                         | Meaningful domain identifier                              |
| Size          | Depends on chosen type                                   | Depends on domain                                         |
| Relationships | Commonly straightforward                                 | May expose sensitive or externally meaningful information |
| Uniqueness    | Requires separate business constraints where appropriate | Often naturally unique                                    |

A common production strategy is to use a surrogate primary key while separately enforcing uniqueness on appropriate business identifiers.

Example:

```sql
CREATE TABLE merchants (
    merchant_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    merchant_code VARCHAR(50) NOT NULL UNIQUE
);
```

## **18.8 Database naming conventions**

Use consistent naming.

An example:

| Object                 | Convention                                          |
| ---------------------- | --------------------------------------------------- |
| Table                  | Plural nouns or established project convention      |
| Column                 | `snake_case`                                        |
| Primary key            | `<entity>_id`                                       |
| Foreign key            | Referenced entity key name                          |
| Index                  | `idx_<table>_<columns>`                             |
| Unique constraint      | `uq_<table>_<columns>`                              |
| Foreign-key constraint | `fk_<table>_<referenced_table>`                     |
| Check constraint       | `chk_<table>_<rule>`                                |
| View                   | `vw_<purpose>` where project convention requires it |

Avoid inconsistent abbreviations and unnecessarily cryptic names.

PostgreSQL folds unquoted identifiers to lowercase, so unquoted lowercase `snake_case` naming is generally the least surprising approach.

# **19. Transactions and ACID properties**

Critical for fintech and transaction systems

Transactions are one of the most important PostgreSQL concepts.

A database transaction groups multiple operations into a logical unit of work.

A transaction should preserve the defined correctness rules of the application.

## **19.1 ACID**

ACID describes four fundamental transaction properties.

A

**Atomicity**

A transaction succeeds as a unit or its transactional effects are rolled back.

C

**Consistency**

A transaction preserves the defined database integrity rules when moving between valid committed states.

I

**Isolation**

Concurrent transactions behave according to the selected isolation level and concurrency-control rules.

D

**Durability**

Successfully committed transactions survive supported crash and recovery scenarios according to the configured durability guarantees.

### **19.2 Atomicity example**

Suppose a transfer moves 500 units from Account A to Account B.

The operation requires:

1. Deduct 500 from Account A.
2. Credit 500 to Account B.
3. Record the transfer.

If one operation fails, the others must not become partially committed.

This is a suitable transactional unit.

### **19.3 Basic transaction syntax**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE account_id = 2;

INSERT INTO transfers (
    source_account_id,
    destination_account_id,
    amount,
    status
)
VALUES (
    1,
    2,
    500,
    'COMPLETED'
);

COMMIT;
```

This is only an illustration; a production transfer also needs checks for sufficient funds, account status, currency consistency, concurrency, idempotency, and affected-row counts.

### **19.4 ROLLBACK**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 1;

ROLLBACK;
```

The transaction's changes are discarded.

### **19.5 Savepoints**

Savepoints provide partial rollback within a transaction.

```sql
BEGIN;

INSERT INTO transactions (
    transaction_id,
    amount
)
VALUES (
    1001,
    25000
);

SAVEPOINT before_optional_record;

INSERT INTO transaction_metadata (
    transaction_id,
    metadata
)
VALUES (
    1001,
    '{"source":"terminal"}'
);

ROLLBACK TO SAVEPOINT before_optional_record;

COMMIT;
```

The transaction retains operations before the savepoint while undoing subsequent transactional changes up to that savepoint.

### **19.6 Transaction states**

A simplified transaction lifecycle:

```
BEGIN
  |
  v
ACTIVE
  |
  +---- Error / ROLLBACK
  |          |
  |          v
  |       ABORTED
  |
  +---- COMMIT
             |
             v
          COMMITTED
```

A transaction that encounters certain SQL errors can enter an aborted state. In such cases, further ordinary statements may fail until the transaction is rolled back or rolled back to a valid savepoint.

## **19.7 Transaction boundaries**

One of the most important application-level responsibilities is selecting the correct transaction boundary.

For example, in a payment processing workflow, consider:

```
Receive authorization request
       |
Validate transaction
       |
Check idempotency
       |
Record pending request
       |
Call external acquirer
       |
Persist authorization outcome
       |
Publish or schedule notification
```

A single PostgreSQL transaction should not necessarily remain open throughout the entire external network call.

Holding database locks and connections while waiting for another service is generally undesirable.

A stronger design may use:

- Short database transactions.
- Durable pending states.
- Idempotency keys.
- Explicit outcome transitions.
- An outbox for asynchronous publication.
- Reconciliation for uncertain external outcomes.

This is particularly important because PostgreSQL cannot atomically commit a local database transaction and an unrelated external bank/acquirer operation without a distributed transaction protocol.

# **20. MVCC — Multi-Version Concurrency Control**

Essential advanced PostgreSQL concept

MVCC is one of PostgreSQL's defining internal mechanisms.

It allows transactions to access consistent versions of rows while multiple transactions concurrently modify data.

The important idea is that a row update does not simply replace the old row in a way that every transaction must immediately observe.

PostgreSQL maintains row versions and determines which versions are visible to a transaction's snapshot.

The PostgreSQL documentation explains that this model enables concurrent readers and writers while maintaining transactional consistency.


## **20.1 Why MVCC exists**

Consider two database sessions:

```
Transaction A                  Transaction B
     |                              |
     | Read balance                 |
     |                              |
     |                         Update balance
     |                              |
     |                         Commit
     |                              |
     | Read using its snapshot      |
```

Without an appropriate concurrency model, one transaction could observe inconsistent intermediate changes made by another.

MVCC provides snapshot-based visibility.

## **20.2 Tuple versions**

A PostgreSQL heap tuple contains transaction-related metadata.

Important internal concepts include:

- `xmin`: Transaction identifier associated with the insertion of a tuple version.
- `xmax`: Transaction identifier associated with the deletion or superseding of a tuple version, subject to PostgreSQL's tuple-state rules.
- Command and visibility metadata.

A simplified example:

Suppose a row initially contains:

```
account_id = 1
balance = 1000
```

Transaction A updates the balance:

```sql
UPDATE accounts
SET balance = 900
WHERE account_id = 1;
```

Conceptually, the database creates a new version.

```
Old tuple version:
    balance = 1000

New tuple version:
    balance = 900
```

The old tuple is no longer considered live for new snapshots after the update commits, but it may remain physically present until cleanup is possible.

This is an important distinction:

**Logical deletion is not necessarily immediate physical removal.**

## **20.3 Snapshot visibility**

A transaction's snapshot determines which row versions it can see.

Visibility depends on transaction status and snapshot rules.

As a result:

- A transaction may see an earlier committed version.
- A transaction does not normally see another transaction's uncommitted data.
- Newer committed changes may or may not be visible depending on the isolation level and snapshot boundary.

## **20.4 MVCC and readers/writers**

PostgreSQL's MVCC design generally allows ordinary reads and writes to proceed concurrently without those reads blocking row modifications in the way conventional exclusive-read locking models might.

However, not all operations are lock-free.

For example:

- Updates acquire relevant locks.
- DDL can require strong table locks.
- Explicit `SELECT ... FOR UPDATE` locks rows.
- Transactions can block one another.
- Conflicts and deadlocks can occur.

The important lesson is that MVCC reduces unnecessary blocking; it does not eliminate locking.

## **20.5 Dead tuples and bloat**

When rows are updated or deleted, old tuple versions may become dead to future snapshots.

They cannot be reclaimed until PostgreSQL determines that no transaction can still require visibility of them.

Over time, dead tuples can accumulate.

This creates:

- Table bloat.
- Index bloat.
- Increased storage use.
- More pages to scan.
- Potential query degradation.

This is why PostgreSQL requires vacuuming.

# **21. VACUUM, ANALYZE, and autovacuum**

Essential database administration

PostgreSQL performs ongoing maintenance to reclaim reusable space, maintain transaction visibility information, and gather statistics for query optimization.

## **21.1 VACUUM**

`VACUUM` makes space from obsolete tuple versions reusable.

```sql
VACUUM transactions;
```

Regular vacuum generally makes space reusable inside the table rather than automatically returning all such space to the operating system.

### **21.2 VACUUM ANALYZE**

```sql
VACUUM ANALYZE transactions;
```

This performs vacuum work and collects query-planner statistics.

### **21.3 ANALYZE**

`ANALYZE` collects statistics describing table contents.

```sql
ANALYZE transactions;
```

PostgreSQL's optimizer uses these statistics to estimate row counts and determine suitable execution plans.


### **21.4 VACUUM FULL**

```sql
VACUUM FULL transactions;
```

This rewrites the table to reclaim space more aggressively.

However, it requires an exclusive lock on the table and can introduce significant I/O and operational disruption.

It should not be used casually on busy production tables.

## **21.5 Autovacuum**

Autovacuum is PostgreSQL's automatic maintenance mechanism.

Its responsibilities include:

- Vacuuming tables.
- Cleaning dead tuples.
- Managing transaction-related cleanup.
- Collecting planner statistics.

It is normally enabled and should not be disabled as a routine performance measure.

### **21.6 Transaction ID wraparound**

PostgreSQL uses finite transaction identifiers.

Because transaction identifiers wrap around, PostgreSQL must prevent very old transaction IDs from being mistaken for newer ones.

Vacuum performs critical freezing work to maintain transaction-ID safety.

Failure to manage transaction wraparound can cause PostgreSQL to enter protective modes that interfere with normal writes.

This is an operational issue that should be monitored seriously.

### **21.7 Important maintenance statistics**

Inspect table statistics:

```sql
SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables;
```

Inspect database statistics:

```sql
SELECT *
FROM pg_stat_database;
```

These metrics help diagnose maintenance problems and changing database workload characteristics.

# **22. Transaction isolation levels**

Critical concurrency concept

Isolation levels define how concurrent transactions observe one another's work and what anomalies are permitted.

PostgreSQL supports the standard SQL isolation-level terminology, with implementation-specific behavior.

The four conventional levels are:

1. Read Uncommitted.
2. Read Committed.
3. Repeatable Read.
4. Serializable.

## **22.1 Read Uncommitted**

SQL standard concept:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
```

In PostgreSQL, Read Uncommitted behaves like Read Committed.

PostgreSQL does not expose dirty reads through this isolation level.

## **22.2 Read Committed**

PostgreSQL's default transaction isolation level.

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

Each ordinary statement obtains a new snapshot.

This means a transaction can see committed changes made by other transactions between its own statements.

Example:

```sql
Transaction A              Transaction B

BEGIN                      BEGIN

SELECT balance
→ 1000

                           UPDATE balance
                           SET balance = 900

                           COMMIT

SELECT balance
→ 900

COMMIT
```

The two reads can return different results.

### **Characteristics**

- Dirty reads: prevented.
- Non-repeatable reads: possible.
- Phantoms: possible.
- Serialization anomalies: possible.

Use cases:

- Conventional transactional applications.
- Most ordinary CRUD operations.
- Short business transactions where each statement can operate on the latest committed snapshot.

### **22.3 Repeatable Read**

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

In PostgreSQL, a transaction sees a consistent snapshot established by its first non-transaction-control statement.

Other transactions can commit changes, but the current transaction generally continues to see its original snapshot.

Example:

```sql
Transaction A              Transaction B

BEGIN REPEATABLE READ      BEGIN

SELECT balance
→ 1000

                           UPDATE balance
                           SET balance = 900

                           COMMIT

SELECT balance
→ 1000

COMMIT
```

The second read continues seeing the original row version.

PostgreSQL's implementation of Repeatable Read is stronger than the minimum SQL-standard definition regarding phantom reads: it prevents phantoms, but serialization anomalies are still possible.

### **22.4 Serializable**

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

Serializable isolation aims to make successful committed transactions behave as though they executed in some serial order.

PostgreSQL implements this using Serializable Snapshot Isolation (SSI).

The system tracks relevant transaction dependencies and detects situations that could lead to serialization anomalies.

Some transactions may fail with a serialization error and must be retried.

### **Important application requirement**

Do not assume that a Serializable transaction always completes successfully.

Application code must handle errors such as:

```
SQLSTATE 40001
serialization_failure
```

A retry mechanism should:

1. Roll back the failed transaction.
2. Start a new transaction.
3. Re-execute the complete transaction logic.
4. Use a bounded retry policy.
5. Handle repeated failure.
6. Ensure external side effects are not duplicated.

This final point is especially important for payment processing.

### **22.5 Isolation-level comparison**

| Anomaly               | Read Committed | Repeatable Read         | Serializable                                     |
| --------------------- | -------------- | ----------------------- | ------------------------------------------------ |
| Dirty read            | Prevented      | Prevented               | Prevented                                        |
| Non-repeatable read   | Possible       | Prevented               | Prevented                                        |
| Phantom read          | Possible       | Prevented in PostgreSQL | Prevented                                        |
| Serialization anomaly | Possible       | Possible                | Prevented for successful serializable executions |

### **22.6 Choosing an isolation level**

| Application requirement         | Typical choice                                                 |
| ------------------------------- | -------------------------------------------------------------- |
| Ordinary CRUD                   | Read Committed                                                 |
| Consistent multi-query snapshot | Repeatable Read                                                |
| Complex concurrent invariants   | Serializable or explicit locking                               |
| Inventory reservation           | Carefully designed atomic updates or locking                   |
| Account transfers               | Transaction design with appropriate row locking and invariants |
| Reporting snapshot              | Repeatable Read, when a consistent snapshot is required        |

Isolation level alone does not guarantee correct business logic.

Correctness also depends on:

- Constraint design.
- Query design.
- Locking.
- Transaction boundaries.
- Retry behavior.
- Idempotency.

# **23. Locks and concurrency management**

MVCC handles ordinary snapshot visibility, but PostgreSQL also uses locks to coordinate conflicting operations.

Locks control access to database resources.

## **23.1 Lock categories**

PostgreSQL has several important lock categories.

### **Table-level locks**

Table-level locks protect operations affecting a table.

Important modes include:

- `ACCESS SHARE`
- `ROW SHARE`
- `ROW EXCLUSIVE`
- `SHARE UPDATE EXCLUSIVE`
- `SHARE`
- `SHARE ROW EXCLUSIVE`
- `EXCLUSIVE`
- `ACCESS EXCLUSIVE`

Examples:

```sql
SELECT * FROM transactions;
```

Acquires an `ACCESS SHARE` table lock.

```sql
INSERT INTO transactions (...) VALUES (...);
```

Acquires a `ROW EXCLUSIVE` table lock.

```sql
ALTER TABLE transactions ADD COLUMN reference TEXT;
```

Typically requires `ACCESS EXCLUSIVE`.

### **23.2 Row-level locking**

PostgreSQL supports row-locking clauses.

`FOR UPDATE`:

```sql
SELECT *
FROM accounts
WHERE account_id = 1
FOR UPDATE;
```

This locks selected rows against conflicting concurrent modifications and locking operations until transaction completion.

`FOR NO KEY UPDATE`:

```sql
SELECT *
FROM accounts
WHERE account_id = 1
FOR NO KEY UPDATE;
```

A weaker row lock than `FOR UPDATE`.

`FOR SHARE`:

```sql
SELECT *
FROM accounts
WHERE account_id = 1
FOR SHARE;
```

Protects selected rows against concurrent updates and deletion while permitting compatible shared locks.

`FOR KEY SHARE`:

```sql
SELECT *
FROM accounts
WHERE account_id = 1
FOR KEY SHARE;
```

A weaker lock that primarily protects referenced key values.

### **23.3 NOWAIT**

Do not wait for a conflicting lock:

```sql
SELECT *
FROM accounts
WHERE account_id = 1
FOR UPDATE NOWAIT;
```

The statement errors if the required lock cannot be acquired immediately.

### **23.4 SKIP LOCKED**

Skip rows that are already locked by conflicting transactions:

```sql
SELECT *
FROM jobs
WHERE status = 'PENDING'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 10;
```

This is particularly useful for concurrent worker queues.

Example workflow:

```
Worker A                 Worker B
   |                         |
Select pending jobs       Select pending jobs
   |                         |
Lock first batch          Skip A's locked rows
   |                         |
Process batch             Process different batch
   |                         |
Commit                    Commit
```

`SKIP LOCKED` intentionally produces an inconsistent view and is suitable for queue-like processing, not general-purpose reporting.

### **23.5 Atomic conditional updates**

An alternative to reading and then writing a balance in separate application steps is to use a single conditional update.

```sql
UPDATE accounts
SET balance = balance - 500
WHERE account_id = 1
  AND balance >= 500
RETURNING balance;
```

If no row is returned, the debit was not applied.

This is a useful way to combine the condition and mutation atomically within one SQL statement.

A full transfer still needs the corresponding credit and transfer record inside an appropriate transaction.

## **23.6 Deadlocks**

A deadlock occurs when transactions wait on one another in a cycle.

Example:

```
Transaction A                 Transaction B

Lock Account 1                 Lock Account 2

Request Account 2              Request Account 1

Wait                           Wait
```

Neither can continue.

PostgreSQL detects deadlocks and aborts one of the transactions to resolve the situation.

### **23.7 Deadlock prevention**

- Lock resources in a consistent order.
- Keep transactions short.
- Avoid unnecessary explicit locks.
- Reduce transaction scope.
- Use proper indexes to reduce the amount of work.
- Avoid interactive user input while a transaction holds locks.
- Design transaction boundaries carefully.

### **23.8 Advisory locks**

Advisory locks are application-defined locks.

They do not automatically correspond to a particular table or row.

Session-level example:

```sql
SELECT pg_advisory_lock(12345);
```

Release:

```sql
SELECT pg_advisory_unlock(12345);
```

Transaction-level example:

```sql
BEGIN;

SELECT pg_advisory_xact_lock(12345);

-- Protected application workflow.

COMMIT;
```

Advisory locks can coordinate:

- Scheduled jobs.
- Resource allocation.
- Application-level critical sections.
- Distributed task coordination.
- Unique business workflows.

They require a carefully designed key strategy and consistent application participation. They do not replace database constraints or transactional correctness.

## **23.9 Inspect active locks**

```sql
SELECT
    pid,
    locktype,
    mode,
    granted,
    relation::regclass
FROM pg_locks;
```

Inspect sessions:

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity;
```

These views are important when investigating blocked queries, long-running transactions, and operational incidents.

# **24. Indexes and database access paths**

Essential performance engineering

An index is a separate data structure that PostgreSQL maintains to accelerate certain data access patterns.

An index helps locate relevant rows without having to scan the entire table.

The PostgreSQL documentation describes indexes as a performance optimization that also adds maintenance overhead to inserts, updates, and deletes.

## **24.1 Why indexes matter**

Consider a table with 10 million transactions.

```sql
SELECT *
FROM transactions
WHERE transaction_id = 1000001;
```

Without a useful index, PostgreSQL may need to scan a large portion of the table.

With an appropriate index, it can locate the matching entry much more efficiently.

Conceptually:

**Without index**

Sequential scan

Row 1

Row 2

...

Row N

**With index**

Index lookup

Index root

Index branch

Matching row

Conceptual comparison, not an exact representation of PostgreSQL's physical page layout.

## **24.2 Create an index**

```sql
CREATE INDEX idx_transactions_status
ON transactions(status);
```

Query:

```sql
SELECT *
FROM transactions
WHERE status = 'SUCCESS';
```

The planner may choose to use the index.

It is not guaranteed to do so.

## **24.3 Index cost**

Indexes provide read benefits but introduce costs:

- Additional storage.
- Maintenance on writes.
- More work for vacuum.
- Potential cache pressure.
- Additional deployment and schema-change considerations.

Creating an index on every column is not a good design strategy.

Create indexes based on actual query patterns and workload measurements.

## **24.4 B-tree index**

Default and most important index

B-tree is the default index type.

```sql
CREATE INDEX idx_transactions_created_at
ON transactions(created_at);
```

It is useful for:

- Equality.
- Range comparisons.
- Ordering.
- Min/max lookups.
- Prefix comparisons for suitable operators and collations.

Examples:

```sql
WHERE transaction_id = 1001
```

```sql
WHERE amount > 10000
```

```sql
ORDER BY created_at DESC
```

B-tree indexes support ordered access.

## **24.5 Unique indexes**

```sql
CREATE UNIQUE INDEX idx_merchants_code
ON merchants(merchant_code);
```

Unique indexes enforce uniqueness.

A `UNIQUE` constraint normally creates the corresponding unique index automatically.

Prefer the declarative constraint when uniqueness is part of the data model.

## **24.6 Hash indexes**

```sql
CREATE INDEX idx_transactions_hash
ON transactions
USING HASH(transaction_id);
```

Hash indexes support equality comparisons.

B-tree is more versatile for most ordinary relational access patterns.

Use hash indexes only after evaluating a specific workload and confirming their benefit.

## **24.7 GIN index**

GIN means Generalized Inverted Index.

It is particularly useful for composite values whose elements are queried individually.

Common applications:

- JSONB containment.
- Array containment.
- Full-text search.

JSONB example:

```sql
CREATE INDEX idx_events_payload_gin
ON device_events
USING GIN(payload);
```

An important distinction: the default JSONB GIN operator class and `jsonb_path_ops` support different operator sets and access patterns.

For workloads mainly using JSONB containment, `jsonb_path_ops` may be worth evaluating:

```sql
CREATE INDEX idx_events_payload_path
ON device_events
USING GIN(payload jsonb_path_ops);
```

Do not create both automatically. Evaluate the actual operators your application uses.

## **24.8 GiST index**

GiST means Generalized Search Tree.

It supports generalized indexing structures.

Applications:

- Geospatial operations through PostGIS.
- Range comparisons.
- Geometric operations.
- Exclusion constraints.
- Similarity-oriented extensions.

Example:

```sql
CREATE INDEX idx_maintenance_period
ON maintenance
USING GIST(maintenance_period);
```

## **24.9 SP-GiST index**

Space-partitioned Generalized Search Tree.

Useful for certain partitionable data structures, such as:

- Point location.
- Prefix trees.
- Geometric searching.
- Specialized data distributions.

## **24.10 BRIN index**

BRIN means Block Range Index.

BRIN stores summaries over physical block ranges rather than an individual detailed index entry for every row.

It is particularly useful for very large tables whose indexed values correlate with their physical row ordering.

Example:

```sql
CREATE INDEX idx_transactions_brin_created
ON transactions
USING BRIN(created_at);
```

Common application:

- Append-heavy event history.
- Time-ordered telemetry.
- Large historical datasets.

BRIN is compact but typically less selective than a suitable B-tree index.

## **24.11 Index comparison**

| Index   | Strong use case                       |
| ------- | ------------------------------------- |
| B-tree  | Equality, ranges, ordering            |
| Hash    | Equality comparisons                  |
| GIN     | JSONB, arrays, full-text search       |
| GiST    | Spatial, range, geometric, exclusion  |
| SP-GiST | Partitioned search structures         |
| BRIN    | Huge tables with physical correlation |

## **24.12 Composite indexes**

An index can cover multiple columns.

```sql
CREATE INDEX idx_transactions_merchant_created
ON transactions(merchant_id, created_at);
```

This can support:

```sql
SELECT *
FROM transactions
WHERE merchant_id = 10
ORDER BY created_at DESC;
```

### **Column order matters**

For a B-tree index:

```
(merchant_id, created_at)
```

is usually most effective when queries constrain the leading `merchant_id` column.

It also supports predicates involving both columns, and certain cases involving the leading column alone.

It is not equivalent to:

```
(created_at, merchant_id)
```

Choose column order according to actual filter and ordering patterns.

### **24.13 Covering indexes and INCLUDE**

An index can include additional non-key columns.

```sql
CREATE INDEX idx_transactions_merchant_status
ON transactions(merchant_id, status)
INCLUDE (amount, created_at);
```

This can help enable index-only scans for queries that need the indexed key columns and included values.

However, index-only scans also depend on heap visibility information.

Adding included columns increases index storage and write maintenance.

## **24.14 Partial indexes**

A partial index indexes only rows satisfying a condition.

```sql
CREATE INDEX idx_pending_transactions
ON transactions(created_at)
WHERE status = 'PENDING';
```

This can be useful when only a relatively small subset of a large table is queried frequently.

Example:

```sql
SELECT *
FROM transactions
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 100;
```

The query predicate must be compatible with the index predicate for the planner to use the partial index.

## **24.15 Expression indexes**

An expression index indexes the result of a computation.

```sql
CREATE INDEX idx_users_lower_email
ON users(lower(email));
```

Query:

```sql
SELECT *
FROM users
WHERE lower(email) = lower('USER@example.com');
```

This is useful for consistent case-insensitive lookup.

## **24.16 Index ordering**

PostgreSQL supports index ordering options.

```sql
CREATE INDEX idx_transactions_created_desc
ON transactions(created_at DESC);
```

A B-tree can often serve reverse-order queries without needing an explicitly reversed index.

However, mixed ordering and null-placement requirements can make the chosen definition relevant.

## **24.17 Index-only scans**

An index-only scan retrieves required values using the index without reading the corresponding heap tuples in cases where visibility information allows it.

Example:

```sql
CREATE INDEX idx_transactions_lookup
ON transactions(merchant_id)
INCLUDE (amount);
```

Query:

```sql
SELECT merchant_id, amount
FROM transactions
WHERE merchant_id = 10;
```

Whether this becomes an index-only scan depends on visibility-map state, planner costs, and query requirements.

## **24.18 Inspect indexes**

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public';
```

Index size:

```sql
SELECT
    indexrelname,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes;
```

Monitor usage statistics, while remembering that statistics reset and access patterns change over time.

## **24.19 Create indexes concurrently**

For production tables, creating an index may interfere with concurrent write operations depending on the operation.

PostgreSQL supports:

```sql
CREATE INDEX CONCURRENTLY idx_transactions_status
ON transactions(status);
```

This reduces the ordinary write-blocking impact but involves additional work, time, and operational considerations.

Important:

- It cannot run inside an ordinary transaction block.
- It can take longer.
- It may leave an invalid index after failure.
- It requires checking the index state afterward.

For large production tables, index creation should be a controlled migration or operational procedure.

# **25. Query planner, optimization, and execution plans**

Essential performance engineering

A database query can be logically correct while still being inefficient.

PostgreSQL uses a cost-based query planner to select execution strategies.

Understanding how to inspect that strategy is one of the most valuable skills for working with large databases.

## **25.1 What is a query planner?**

The query planner evaluates alternative ways of executing a SQL statement.

For example:

```sql
SELECT *
FROM transactions
WHERE merchant_id = 1001;
```

Possible strategies:

**Sequential scan**

Read table pages and test each row.

**Index scan**

Use a relevant index to locate matching rows.

**Bitmap index and heap scan**

Collect matching tuple locations through indexes, then visit the appropriate heap pages.

The cheapest estimated strategy is selected based on the planner's cost model.

## **25.2 Cost-based optimization**

PostgreSQL estimates the cost of alternative operations.

It considers:

- Table size.
- Index availability.
- Estimated row counts.
- Column statistics.
- Selectivity.
- Data distribution.
- Join order.
- Join strategy.
- Available memory.
- I/O cost assumptions.
- CPU cost assumptions.
- Parallel execution opportunities.

### **25.3 Selectivity**

Selectivity describes how much of a dataset satisfies a predicate.

Suppose a transaction table contains 1 million rows.

```sql
WHERE status = 'SUCCESS'
```

If 950,000 rows match, the predicate is not particularly selective.

If only 100 rows match, the predicate is highly selective.

A selective condition often makes an index more useful, although the final decision depends on the complete query and cost estimates.

### **25.4 Cardinality estimation**

Cardinality refers to the estimated number of rows produced by an operation.

An incorrect cardinality estimate can result in an inefficient plan.

For example:

```
Estimated rows: 100
Actual rows: 500,000
```

The optimizer may choose a plan appropriate for a small result even though the actual result is large.

This is why maintaining good database statistics matters.

## **25.5 EXPLAIN**

`EXPLAIN` displays the planned execution strategy.

```sql
EXPLAIN
SELECT *
FROM transactions
WHERE status = 'SUCCESS';
```

Example output:

```sql
Seq Scan on transactions
  Filter: (status = 'SUCCESS')
```

This indicates a sequential scan followed by filtering.

## **25.6 EXPLAIN ANALYZE**

`EXPLAIN ANALYZE` executes the query and reports actual execution information.

```sql
EXPLAIN ANALYZE
SELECT *
FROM transactions
WHERE status = 'SUCCESS';
```

This provides:

- Estimated cost.
- Actual execution time.
- Estimated row count.
- Actual row count.
- Number of loops.
- Execution plan nodes.

**Important:** `EXPLAIN ANALYZE` actually executes the statement. For an `UPDATE`, `DELETE`, or other modifying statement, this means the data modification really occurs unless protected by an appropriate transaction that is rolled back.

## **25.7 Detailed EXPLAIN options**

```sql
EXPLAIN (
    ANALYZE,
    BUFFERS,
    VERBOSE,
    SETTINGS,
    WAL,
    FORMAT JSON
)
SELECT *
FROM transactions
WHERE merchant_id = 1001;
```

Useful options:

| Option        | Purpose                                                     |
| ------------- | ----------------------------------------------------------- |
| `ANALYZE`     | Execute statement and report actual measurements.           |
| `BUFFERS`     | Report buffer activity.                                     |
| `VERBOSE`     | Provide additional details.                                 |
| `SETTINGS`    | Show relevant non-default planner settings.                 |
| `WAL`         | Report WAL-related activity for applicable operations.      |
| `TIMING`      | Report timing information per plan node when enabled.       |
| `SUMMARY`     | Include summary information.                                |
| `FORMAT JSON` | Provide machine-readable execution plan output.             |
| `MEMORY`      | Report relevant planner memory information where supported. |
| `SERIALIZE`   | Account for output serialization work.                      |

## **25.8 Understanding a plan**

Consider a simplified plan:

```
Nested Loop
  -> Index Scan using merchants_pkey
       Index Cond: merchant_id = 1001
  -> Index Scan using transactions_merchant_idx
       Index Cond: merchant_id = merchants.merchant_id
```

Interpretation:

1. PostgreSQL locates a merchant through its primary-key index.
2. It searches related transactions using a second index.
3. It combines the results through a nested-loop strategy.

### **Important plan terms**

| Term              | Meaning                                                           |
| ----------------- | ----------------------------------------------------------------- |
| Seq Scan          | Sequential table scan.                                            |
| Index Scan        | Index lookup with heap access.                                    |
| Index Only Scan   | Retrieves values from an index when visibility conditions permit. |
| Bitmap Index Scan | Produces matching tuple locations from an index.                  |
| Bitmap Heap Scan  | Fetches heap pages based on a bitmap.                             |
| Nested Loop       | Nested-loop join.                                                 |
| Hash Join         | Hash-based join.                                                  |
| Merge Join        | Sort/merge-based join.                                            |
| Sort              | Ordering operation.                                               |
| Aggregate         | Aggregation.                                                      |
| HashAggregate     | Hash-based aggregation.                                           |
| GroupAggregate    | Grouped aggregation over ordered input.                           |
| Gather            | Collects parallel worker results.                                 |
| Gather Merge      | Merges sorted results from parallel workers.                      |
| Materialize       | Stores intermediate results for reuse.                            |
| Memoize           | Caches results of parameterized operations in applicable plans.   |

## **25.9 Estimated versus actual rows**

Suppose:

```
Index Scan
  (rows=100)
  (actual rows=100000)
```

This is a large estimation discrepancy.

Possible causes:

- Stale statistics.
- Data skew.
- Correlated columns.
- Inadequate statistics targets.
- Parameter-sensitive behavior.
- Changes in data distribution.

Investigate before changing planner configuration.

## **25.10 Query optimization workflow**

1. **Identify the slow query**

   Use `pg_stat_statements`, application traces, or database monitoring.
2. **Inspect the query plan**

   Run `EXPLAIN (ANALYZE, BUFFERS)`.
3. **Compare estimates and actuals**

   Look for cardinality discrepancies and expensive plan nodes.
4. **Inspect indexes and predicates**

   Evaluate filtering, joins, sort requirements, and index usefulness.
5. **Check table statistics**

   Verify autovacuum and `ANALYZE` behavior.
6. **Improve SQL or schema design**

   Change only what measurement supports.
7. **Benchmark again**

   Verify that the improvement is real and does not degrade other workloads.

## **25.11 Statistics and extended statistics**

PostgreSQL gathers column statistics for planner decisions.

For example:

```sql
ANALYZE transactions;
```

To inspect available statistics:

```sql
SELECT *
FROM pg_stats
WHERE tablename = 'transactions';
```

If two columns are correlated, single-column statistics may be insufficient.

PostgreSQL supports extended statistics.

```sql
CREATE STATISTICS stats_merchant_status
    (dependencies, mcv, ndistinct)
ON merchant_id, status
FROM transactions;

ANALYZE transactions;
```

Statistics kinds:

| Kind           | Purpose                                           |
| -------------- | ------------------------------------------------- |
| `dependencies` | Functional dependency information.                |
| `mcv`          | Multicolumn most-common-value information.        |
| `ndistinct`    | Distinct-value estimates for column combinations. |

These statistics can improve estimates for queries involving correlated columns.

# **26. Query optimization best practices**

## **26.1 Avoid SELECT \***

Prefer:

```sql
SELECT
    transaction_id,
    amount,
    status
FROM transactions;
```

Rather than retrieving unnecessary columns.

## **26.2 Avoid applying unnecessary functions to indexed columns**

Potentially problematic:

```sql
SELECT *
FROM transactions
WHERE DATE(created_at) = DATE '2026-11-19';
```

The expression may prevent ordinary use of an index on `created_at`.

Prefer a range:

```sql
SELECT *
FROM transactions
WHERE created_at >= TIMESTAMPTZ '2026-11-19 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2026-11-20 00:00:00+00';
```

The exact boundaries should reflect the business timezone.

Alternatively, use an appropriate expression index if the expression is genuinely the intended access pattern.

## **26.3 Avoid unnecessary DISTINCT**

`DISTINCT` may require extra sorting or hashing.

Do not add it simply to hide incorrect join cardinality.

Find the underlying reason for duplicated rows.

## **26.4 Avoid N+1 queries**

A common ORM performance problem.

For example:

```sql
for merchant in merchants:    transactions = Transaction.objects.filter(        merchant=merchant    )
```

This may execute one query to retrieve merchants and a separate query for each merchant's transactions.

Use appropriate eager loading or aggregation.

In Django:

```
Merchant.objects.prefetch_related("transactions")
```

or:

```
Merchant.objects.select_related("district")
```

Choose the appropriate method based on relationship type.

## **26.5 Batch operations**

Instead of issuing many separate inserts:

```sql
INSERT INTO transactions (merchant_id, amount)
VALUES
    (1, 100),
    (1, 200),
    (2, 300);
```

For large datasets, consider:

```sql
COPY transactions
FROM STDIN
WITH (FORMAT CSV);
```

Bulk operations can greatly reduce per-statement overhead.

## **26.6 Use pagination deliberately**

Prefer keyset pagination for large, continuously changing result sets.

Offset pagination can become expensive when the offset is very large and can produce unstable results under concurrent changes without a consistent snapshot.

## **26.7 Avoid unnecessary long-running transactions**

Long-running transactions can:

- Retain old MVCC snapshots.
- Delay dead-tuple cleanup.
- Increase vacuum pressure.
- Hold locks.
- Consume connections.
- Affect operational reliability.

Keep database transactions focused and short.

# **27. PostgreSQL administrative system catalogs**

PostgreSQL maintains internal catalogs and statistical views that describe the database itself.

These are essential for administration and debugging.

## **27.1 Information schema**

PostgreSQL supports the SQL-standard `information_schema`.

Examples:

```sql
SELECT *
FROM information_schema.tables;
```

Columns:

```sql
SELECT *
FROM information_schema.columns
WHERE table_name = 'transactions';
```

Constraints:

```sql
SELECT *
FROM information_schema.table_constraints;
```

This is useful for cross-database-compatible metadata queries.

## **27.2 PostgreSQL system catalogs**

Important system catalogs:

| Catalog         | Purpose                                       |
| --------------- | --------------------------------------------- |
| `pg_class`      | Tables, indexes, and other relation metadata. |
| `pg_namespace`  | Schemas.                                      |
| `pg_attribute`  | Relation attributes.                          |
| `pg_type`       | Data type definitions.                        |
| `pg_constraint` | Constraints.                                  |
| `pg_index`      | Index metadata.                               |
| `pg_database`   | Database metadata.                            |
| `pg_roles`      | Role definitions through a catalog view.      |
| `pg_proc`       | Functions and procedures.                     |
| `pg_statistic`  | Planner statistics.                           |
| `pg_depend`     | Object dependencies.                          |
| `pg_extension`  | Installed extensions.                         |

Example:

```sql
SELECT
    n.nspname AS schema_name,
    c.relname AS relation_name,
    c.relkind
FROM pg_class c
JOIN pg_namespace n
    ON n.oid = c.relnamespace
WHERE n.nspname NOT IN (
    'pg_catalog',
    'information_schema'
);
```

## **27.3 Important monitoring views**

| View                     | Purpose                                |
| ------------------------ | -------------------------------------- |
| `pg_stat_activity`       | Current database sessions and queries. |
| `pg_stat_database`       | Database-level activity statistics.    |
| `pg_stat_user_tables`    | Table statistics.                      |
| `pg_stat_user_indexes`   | Index access statistics.               |
| `pg_statio_user_tables`  | Table I/O statistics.                  |
| `pg_statio_user_indexes` | Index I/O statistics.                  |
| `pg_stat_replication`    | Replication sender information.        |
| `pg_stat_wal_receiver`   | WAL receiver information.              |
| `pg_locks`               | Lock information.                      |
| `pg_stat_archiver`       | WAL archiving statistics.              |

### **27.4 Inspect active queries**

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state,
    wait_event_type,
    wait_event,
    query_start,
    query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY query_start;
```

For operational monitoring, inspect only the information necessary and apply access controls because query text can sometimes contain sensitive values.

### **27.5 Find long-running queries**

```sql
SELECT
    pid,
    now() - query_start AS duration,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
```

### **27.6 Find unused or rarely used indexes**

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

An index with zero scans is not automatically safe to remove.

It may be required for:

- Constraints.
- Referential integrity.
- Rare but critical operations.
- Periodic workloads.
- Workloads since the last statistics reset.

Always inspect its purpose before removal.

# **28. PostgreSQL — Knowledge checkpoints**

At this stage, you should understand the following foundational and intermediate database engineering concepts:

| Area              | Concepts to master                                           |
| ----------------- | ------------------------------------------------------------ |
| Relational theory | Relations, tuples, attributes, keys, functional dependencies |
| Database design   | ERD, cardinality, normalization, denormalization             |
| SQL               | DDL, DML, querying, aggregation, joins, CTEs                 |
| Advanced SQL      | Window functions, recursive queries, lateral joins           |
| Data types        | Numeric, temporal, UUID, JSONB, arrays, ranges               |
| Integrity         | Primary keys, foreign keys, unique, check, exclusion         |
| Transactions      | ACID, commit, rollback, savepoints                           |
| Concurrency       | MVCC, snapshots, isolation levels, row and table locks       |
| Maintenance       | Vacuum, analyze, autovacuum, transaction freezing            |
| Indexing          | B-tree, Hash, GIN, GiST, SP-GiST, BRIN                       |
| Optimization      | Query planner, cardinality, statistics, EXPLAIN ANALYZE      |
| Administration    | Catalogs, system views, session and index monitoring         |

## **29. Practical database design exercise**

Build a small PostgreSQL database representing a payment platform.

![](./assets/oltp_operations.jpg)

Suggested entities:

```
payment_platform
│
├── core
│   ├── users
│   ├── roles
│   └── user_roles
│
├── merchant
│   ├── merchants
│   ├── merchant_documents
│   └── merchant_contacts
│
├── terminal
│   ├── terminals
│   ├── terminal_configurations
│   └── terminal_events
│
├── payment
│   ├── transactions
│   ├── transaction_events
│   ├── transaction_reversals
│   └── idempotency_records
│
├── settlement
│   ├── settlements
│   └── settlement_items
│
└── audit
    └── audit_events
```

Implement the following:

1. Design the ERD and establish all relationships.
2. Define data types, primary keys, foreign keys, and constraints.
3. Normalize the operational schema.
4. Implement transaction creation and idempotency.
5. Create appropriate indexes for realistic query patterns.
6. Write queries for daily transaction reports.
7. Implement reconciliation queries.
8. Test concurrent balance and transaction operations.
9. Inspect query plans and optimize slow queries.
10. Document data retention, auditability, backup, and recovery requirements.

For financial software, use synthetic data in development and keep payment identifiers, credentials, cryptographic material, and sensitive authentication data out of test fixtures and logs.

# **30. Next PostgreSQL installment**

The following advanced sections complete the PostgreSQL technical reference:

- **WAL and storage internals:** Heap files, pages, tuple layout, TOAST, WAL records, checkpoints, background writer.
- **Replication:** Physical, streaming, synchronous, asynchronous, logical replication, slots, failover.
- **Backup and recovery:** `pg_dump`, `pg_restore`, physical backup, WAL archiving, PITR, disaster recovery.
- **Security:** Roles, privileges, authentication, TLS, `pg_hba.conf`, RLS, auditing, encryption considerations.
- **Administration:** Configuration, memory, connection limits, autovacuum tuning, tablespaces, extensions.
- **Performance:** Connection pooling, partitioning, materialized views, query-statistics extensions, workload analysis.
- **Ecosystem:** PostGIS, pg_stat_statements, pgvector, TimescaleDB, PgBouncer, Patroni.
- **Python and Rust integration:** Django ORM, SQLAlchemy, Psycopg, SQLx, transactions, migrations, pooling.
- **Production architecture:** HA, observability, security, operations, deployment, migration strategy.

After PostgreSQL, we move to **Part 05 — Redis**, covering its data structures, internal architecture, persistence, replication, caching, streams, messaging, and distributed-system use cases.

## **Primary technical references**

- [PostgreSQL 18 documentation](https://www.postgresql.org/docs/18/?utm_source=chatgpt.com)
- [PostgreSQL 19 documentation and release-candidate reference](https://www.postgresql.org/docs/19/?utm_source=chatgpt.com)
- [Data definition](https://www.postgresql.org/docs/18/ddl.html?utm_source=chatgpt.com)
- [Data manipulation](https://www.postgresql.org/docs/18/dml.html?utm_source=chatgpt.com)
- [Concurrency control](https://www.postgresql.org/docs/18/mvcc.html?utm_source=chatgpt.com)
- [Indexes](https://www.postgresql.org/docs/18/indexes.html?utm_source=chatgpt.com)
- [Performance tips](https://www.postgresql.org/docs/18/performance-tips.html?utm_source=chatgpt.com)

**Key learning objective:** Become capable of designing, querying, optimizing, securing, and operating PostgreSQL databases—not merely connecting to them through an ORM.


## **31. PostgreSQL version and compatibility strategy**

One important update to the earlier version overview: the official PostgreSQL announcement retrieved for November 12, 2026, identifies PostgreSQL 18.7, 17.12, 16.16, 15.20, 14.25, and PostgreSQL 19 RC 2. The PostgreSQL project had scheduled PostgreSQL 19 general availability for November 19, 2026, but the latest release announcement available in the retrieved sources still describes it as a release candidate. I cannot independently confirm the final GA announcement from that evidence.

For the rest of this chapter:

- PostgreSQL 18 is the stable implementation reference.
- PostgreSQL 19 documentation is useful for understanding upcoming and newly documented capabilities.
- Always check the exact installed server version before applying a configuration, migration, or operational procedure.

Check the server:

```sql
SELECT version();

SHOW server_version;

SHOW server_version_num;
```

From the command line:

```
psql --version
postgres --version
pg_ctl --version
```

Remember that the `psql` client version and PostgreSQL server version can differ.

# **32. Physical storage architecture**

Advanced database internals

To understand PostgreSQL performance and reliability, it is important to understand how records are physically represented and stored.

The relational model describes logical tables and rows. PostgreSQL must translate these structures into physical files and pages on persistent storage.

## **32.1 Database storage hierarchy**

A simplified storage organization:

```
PostgreSQL Cluster
       |
       +---- Base directory
       |       |
       |       +---- Database OID
       |               |
       |               +---- Relation files
       |                       |
       |                       +---- Main fork
       |                       +---- FSM fork
       |                       +---- VM fork
       |                       +---- Init fork, if applicable
       |
       +---- Global catalogs
       |
       +---- WAL directory (pg_wal)
       |
       +---- Transaction status information
       |
       +---- Configuration and control files
```

PostgreSQL stores database objects using files called relations.

Relations include:

- Tables.
- Indexes.
- Materialized views.
- Sequences.
- Other storage-backed database objects.

A table and its indexes are separate physical relations.

## **32.2 Relation files**

PostgreSQL commonly stores relation data in the cluster's `base` directory for database-local objects.

Each database has an internal object identifier (OID).

A simplified example:

```
$PGDATA/
│
├── base/
│   ├── 16384/
│   │   ├── 16385
│   │   ├── 16386
│   │   ├── 16385_fsm
│   │   └── 16385_vm
│   │
│   └── 16390/
│
├── global/
├── pg_wal/
├── pg_xact/
├── pg_multixact/
├── pg_subtrans/
└── pg_tblspc/
```

These names are internal implementation details. Do not manipulate these files directly while PostgreSQL is running.

Inspect the data directory:

```sql
SHOW data_directory;
```

Inspect a table's physical relation file:

```sql
SELECT pg_relation_filepath('transactions');
```

Inspect its physical size:

```sql
SELECT pg_size_pretty(
    pg_relation_size('transactions')
);
```

## **32.3 Database pages**

PostgreSQL stores table and index data in fixed-sized pages.

The default page size is commonly 8 KB.

The physical page layout includes:

1. Page header.
2. Item identifier array.
3. Free space.
4. Stored tuples or index entries.
5. Access-method-specific special space.

![](./assets/postgres_page_layout.jpg)

The PostgreSQL documentation describes the page structure, including the page header and tuple item identifiers.

### **Page components**

| Component        | Purpose                                   |
| ---------------- | ----------------------------------------- |
| Page header      | Stores metadata describing the page.      |
| Item identifiers | Reference stored tuples or index entries. |
| Free space       | Space available for future allocation.    |
| Items            | Actual row or index data.                 |
| Special space    | Storage-access-method-specific metadata.  |

The item identifiers provide indirection: the tuple can be moved within a page while its item identifier continues to identify its location.

This is an important reason why direct physical interpretation of PostgreSQL tuple positions should be approached carefully.

## **32.4 Heap storage**

Ordinary PostgreSQL tables are commonly stored using a heap-organized storage model.

A heap table is not physically maintained in primary-key sort order.

For example:

```sql
CREATE TABLE transactions (
    transaction_id BIGINT PRIMARY KEY,
    merchant_id BIGINT NOT NULL,
    amount BIGINT NOT NULL
);
```

The presence of a primary key creates a unique B-tree index by default, but does not mean the heap itself is always sorted by `transaction_id`.

A sequential scan can therefore visit rows in physical page order rather than primary-key order.

## **32.5 Tuple structure**

A heap tuple contains information used for:

- Visibility.
- Transaction tracking.
- Null representation.
- Column values.
- Physical tuple identification.

Important metadata:

| Field    | Purpose                                                           |
| -------- | ----------------------------------------------------------------- |
| `xmin`   | Transaction ID associated with tuple insertion.                   |
| `xmax`   | Transaction-related deletion or superseding information.          |
| `ctid`   | Physical tuple identifier, represented by page and item position. |
| `t_ctid` | Internal tuple identifier information.                            |

`ctid` is useful for internal inspection and certain maintenance operations, but it should not be used as a stable business identifier.

For example, an update may create a new tuple version with a different `ctid`.

## **32.6 Heap tuple updates**

Consider:

```sql
UPDATE accounts
SET balance = 900
WHERE account_id = 1;
```

Conceptually, PostgreSQL creates a new tuple version.

```
Before:

Tuple A
balance = 1000

After:

Old Tuple A
balance = 1000
      |
      | Superseded
      v
New Tuple B
balance = 900
```

The old version becomes eligible for cleanup when no active snapshot can require it.

This is related to MVCC and vacuuming.

### **HOT updates**

HOT stands for Heap-Only Tuple.

PostgreSQL can sometimes perform an update without creating new index entries when:

- The update does not modify columns required by indexes or their predicates.
- Sufficient space exists on the same heap page.
- The update satisfies the applicable HOT conditions.

HOT updates reduce index maintenance overhead.

This is one reason table fillfactor and update patterns can matter for write-heavy workloads.

### **Fillfactor**

The fillfactor determines how densely a table or index is initially packed during applicable storage operations.

Example:

```sql
CREATE TABLE transactions (
    transaction_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount BIGINT NOT NULL,
    status TEXT NOT NULL
)
WITH (fillfactor = 80);
```

A lower table fillfactor may reserve additional free space for updates, potentially helping HOT updates on heavily modified tables.

It also increases the number of pages required.

For indexes:

```sql
CREATE INDEX idx_transactions_merchant
ON transactions(merchant_id)
WITH (fillfactor = 85);
```

Do not set fillfactor values arbitrarily. Evaluate the actual update pattern and storage trade-off.

## **32.7 FSM — Free Space Map**

The Free Space Map tracks approximate available space in relation pages.

It helps PostgreSQL find pages that can accommodate new tuples.

The FSM is not the same as the actual heap data.

## **32.8 Visibility Map**

The Visibility Map tracks page-level visibility information.

Important states include:

- All-visible: tuples on the page are visible to all relevant transactions.
- All-frozen: tuples have been frozen for transaction-ID aging purposes.

This supports vacuum efficiency and index-only scans.

## **32.9 TOAST**

TOAST means *The Oversized-Attribute Storage Technique*.

PostgreSQL uses TOAST to handle values that are too large to fit efficiently inside ordinary heap tuples.

For example:

```sql
CREATE TABLE documents (
    document_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    content TEXT
);
```

A large `content` field may be compressed or stored out-of-line in a related TOAST relation.

![HSTORE vs JSONB in PostgreSQL](./assets/toast.jpg)

TOAST behavior is largely transparent to SQL queries.

It is useful for:

- Large text.
- JSONB values.
- Binary data.
- Large variable-length attributes.

The official documentation describes how large values can be compressed or broken into physical storage chunks.

### **TOAST storage strategies**

Relevant storage settings include:

| Strategy   | Behavior                                                            |
| ---------- | ------------------------------------------------------------------- |
| `PLAIN`    | No compression or out-of-line storage.                              |
| `EXTENDED` | Compression and out-of-line storage where appropriate.              |
| `EXTERNAL` | Out-of-line storage without compression.                            |
| `MAIN`     | Prefers inline storage but permits external storage when necessary. |

These strategies are mainly relevant for variable-length data types that support TOAST.

## **32.10 Large objects versus BYTEA**

PostgreSQL offers two ways of storing binary content.

**BYTEA**

Stores binary data as a column value and is usually the simpler choice for bounded binary payloads.

**Large Objects**

A separate PostgreSQL subsystem designed to handle larger binary values through an object identifier and streaming-oriented access APIs.

For most application designs:

- Store ordinary data in relational tables.
- Use `BYTEA` for appropriately sized binary attributes.
- Use external object storage for very large files where appropriate.
- Use Large Objects only when their lifecycle and API behavior actually fit the requirement.

# **33. WAL — Write-Ahead Logging**

Critical database reliability concept

Write-Ahead Logging is one of the most important parts of PostgreSQL's storage and recovery architecture.

WAL allows PostgreSQL to recover from crashes by replaying recorded changes.

The central principle is:

**The log record describing a change must be made durable before the corresponding modified data page is required to be durable.**

This is known as write-ahead logging.

## **33.1 Why WAL exists**

Consider a database operation:

```sql
UPDATE accounts
SET balance = 900
WHERE account_id = 1;
```

The affected heap page might initially exist in memory.

PostgreSQL does not need to immediately write the modified heap page to the database file.

Instead, it produces WAL records describing the changes.

The WAL can be flushed to durable storage before the modified data page is written later.

![](./assets/postgres_write.jpg)


### **Simplified sequence**

```
Client transaction
       |
       v
Modify data in shared buffers
       |
       v
Generate WAL records
       |
       v
WAL buffer
       |
       v
Flush WAL to persistent storage
       |
       v
Commit acknowledged
       |
       v
Dirty heap/index pages written later
       |
       v
Checkpoint and continued recovery readiness
```

The exact timing depends on configuration and transaction operations.

## **33.2 WAL segments**

WAL records are stored in sequential segment files under:

```
$PGDATA/pg_wal/
```

The default WAL segment size is commonly 16 MB, though it is determined when the PostgreSQL server is built and initialized.

A WAL filename identifies a segment in the WAL sequence.

WAL is not ordinary application data. It is an ordered history of database changes used for crash recovery and, when configured, replication and point-in-time recovery.

## **33.3 LSN — Log Sequence Number**

LSN means Log Sequence Number.

It represents a location in the WAL byte stream.

PostgreSQL commonly expresses LSNs in this format:

```
0/16B6C50
```

Inspect current WAL position:

```sql
SELECT pg_current_wal_lsn();
```

Difference between WAL positions:

```sql
SELECT
    pg_wal_lsn_diff(
        '0/2000000',
        '0/1000000'
    );
```

LSNs are extremely important when examining replication lag, WAL generation, and recovery locations.

## **33.4 WAL records**

WAL records describe operations required to reconstruct database state.

Depending on the operation, records can include information about:

- Heap changes.
- Index changes.
- Transaction commits.
- Checkpoints.
- Relation metadata changes.
- Other storage-level operations.

WAL is designed for crash recovery and replication, not as an application-level audit log.

An application should not depend on reading raw WAL as its sole business-history mechanism.

## **33.5 Commit and WAL flushing**

PostgreSQL supports different commit durability behaviors.

A key configuration parameter is:

```sql
SHOW synchronous_commit;
```

Common values include:

| Setting        | General behavior                                                          |
| -------------- | ------------------------------------------------------------------------- |
| `on`           | Waits for local WAL flush before reporting commit success.                |
| `off`          | Can acknowledge a commit before local WAL has been flushed.               |
| `local`        | Waits for local WAL flush, without waiting for synchronous standbys.      |
| `remote_write` | Also waits for synchronous standby operating-system write acknowledgment. |
| `remote_flush` | Waits for synchronous standby WAL flush acknowledgment.                   |
| `remote_apply` | Waits for synchronous standby replay/application acknowledgment.          |

The remote modes depend on synchronous replication configuration.

### **Important fintech consideration**

Do not disable important durability guarantees merely to reduce commit latency.

For systems that record financial transactions, the consequences of acknowledged commits being lost after certain failures must be understood explicitly.

## **33.6**`fsync`

PostgreSQL uses synchronization operations to ensure data reaches durable storage.

Inspect:

```sql
SHOW fsync;
```

`fsync=off` can significantly weaken durability and may risk unrecoverable corruption following system failure.

It should not be treated as a harmless tuning optimization.

## **33.7 Full-page writes**

```sql
SHOW full_page_writes;
```

With full-page writes enabled, PostgreSQL logs a full-page image on the first modification of a page after a checkpoint in circumstances where this mechanism applies.

This protects against certain torn-page scenarios.

Disabling full-page writes can reduce WAL volume but increases recovery risk unless another sufficiently strong protection mechanism is in place.

## **33.8 WAL buffers**

```sql
SHOW wal_buffers;
```

WAL buffers temporarily hold WAL records before they are written out.

PostgreSQL manages WAL buffer flushing automatically, subject to transaction and configuration requirements.

# **34. Checkpoints and background writing**

A checkpoint establishes a recovery point by ensuring that required dirty data pages are written to persistent storage and that associated checkpoint metadata is recorded.

## **34.1 Why checkpoints exist**

Without checkpoints, after a crash PostgreSQL might have to replay a very large amount of WAL from an old recovery point.

Checkpoints limit how far back crash recovery must normally start.

```
Previous checkpoint
       |
       v
WAL records
       |
       v
Modified pages
       |
       v
New checkpoint
       |
       v
Additional WAL records
```

## **34.2 Checkpoint process**

A simplified checkpoint operation involves:

1. Establishing the checkpoint boundary.
2. Identifying and coordinating dirty buffers.
3. Writing required data pages.
4. Recording checkpoint-related information in WAL.
5. Advancing the recovery point when the operation completes.

PostgreSQL's actual checkpoint machinery is more complex and works alongside the background writer and WAL writer.

## **34.3 Background writer**

The background writer progressively writes dirty shared-buffer pages.

Its role is distinct from the checkpointer.

A simplified distinction:

| Component         | Main role                                   |
| ----------------- | ------------------------------------------- |
| WAL writer        | Writes WAL buffers to WAL files.            |
| Background writer | Writes dirty data buffers progressively.    |
| Checkpointer      | Performs coordinated checkpoint processing. |
| Backend process   | Can also write dirty pages when necessary.  |

## **34.4 Checkpoint configuration**

Important settings include:

```sql
SHOW checkpoint_timeout;

SHOW checkpoint_completion_target;

SHOW max_wal_size;

SHOW min_wal_size;
```

General tuning considerations:

- Avoid unnecessarily frequent checkpoints.
- Monitor WAL generation rate.
- Monitor checkpoint duration.
- Avoid excessive write bursts.
- Understand disk throughput.
- Monitor recovery-time objectives.
- Test changes under realistic workloads.

Do not tune these values independently of storage performance and recovery requirements.

## **34.5 Monitor WAL**

```sql
SELECT
    pg_current_wal_lsn();
```

PostgreSQL 18 provides WAL statistics through:

```sql
SELECT *
FROM pg_stat_wal;
```

Useful fields include WAL records, full-page images, generated WAL bytes, and write/sync metrics where available.

# **35. Crash recovery**

Crash recovery allows PostgreSQL to restore database consistency after an unexpected server or operating-system failure.

## **35.1 Recovery workflow**

```
Database process fails
       |
       v
Server restarts
       |
       v
Read last valid checkpoint
       |
       v
Identify required WAL range
       |
       v
Replay WAL records
       |
       v
Restore database consistency
       |
       v
Accept normal connections
```

PostgreSQL replays WAL from a valid recovery point.

A crash can leave data files containing pages from different points in time. WAL replay is what reconciles them into a consistent database state.

## **35.2 Crash recovery versus point-in-time recovery**

These concepts are different.

**Crash recovery**

Brings the database back to a consistent state using the existing database files and locally available WAL.

**Point-in-time recovery**

Restores a database from a base backup and replays archived WAL until a chosen recovery target.

The first is routine failure recovery; the second is a backup and disaster-recovery procedure.

# **36. Database backup and restoration**

Critical production operations

A database that has never been successfully restored from a backup is not a reliably backed-up database.

PostgreSQL provides several backup approaches.

Three important categories:

1. Logical backup.
2. Physical backup.
3. Continuous WAL archiving with point-in-time recovery.

The official backup documentation distinguishes these approaches and explains their different recovery properties.

## **36.1 Logical backup**

Logical backups export database objects and data through SQL-level representations.

Tools include:

- `pg_dump`
- `pg_dumpall`
- `pg_restore`

### **pg_dump**

Back up a single database:

```
pg_dump \
    -h localhost \
    -p 5432 \
    -U postgres \
    -d payment_platform \
    -F c \
    -f payment_platform.dump
```

The `-F c` option creates a custom-format archive.

### **Backup formats**

| Format    | Flag   | Characteristics                                     |
| --------- | ------ | --------------------------------------------------- |
| Plain SQL | `-F p` | SQL statements, restored using psql.                |
| Custom    | `-F c` | Flexible archive format, restored using pg_restore. |
| Directory | `-F d` | Directory archive, supporting parallel operations.  |
| Tar       | `-F t` | Tar archive format.                                 |

### **36.2 Restore from SQL**

Plain SQL dump:

```
psql \
    -h localhost \
    -U postgres \
    -d payment_platform \
    -f backup.sql
```

Custom archive:

```
pg_restore \
    -h localhost \
    -U postgres \
    -d payment_platform \
    payment_platform.dump
```

Create the database first if necessary.

### **36.3 Restore with cleanup**

```
pg_restore \
    --clean \
    --if-exists \
    -h localhost \
    -U postgres \
    -d payment_platform \
    payment_platform.dump
```

This can drop objects before restoring them. Use with care because it can destroy existing objects.

### **36.4 Restore in parallel**

```
pg_restore \
    -j 4 \
    -h localhost \
    -U postgres \
    -d payment_platform \
    payment_platform.dump
```

The `-j` option uses parallel workers for supported archive restoration operations.

### **36.5 pg_dumpall**

`pg_dumpall` exports an entire PostgreSQL cluster at the SQL level.

```
pg_dumpall \
    -h localhost \
    -U postgres \
    > cluster_backup.sql
```

Unlike a single-database dump, it includes cluster-wide objects such as roles and tablespaces.

### **36.6 Logical backup limitations**

Logical dumps are useful for:

- Database migration.
- Object-level restoration.
- Cross-version migration workflows.
- Selective table restoration.
- Portable SQL-level exports.

They do not provide continuous WAL history and cannot directly support physical point-in-time recovery by themselves.

## **36.7 Physical backup**

Physical backups copy the underlying database cluster's storage files in a PostgreSQL-consistent manner.

The standard tool is:

```
pg_basebackup
```

Example:

```
pg_basebackup \
    -h primary-db \
    -p 5432 \
    -U backup_user \
    -D /backups/payment_platform \
    -Fp \
    -Xs \
    -P
```

Options:

| Option | Meaning                      |
| ------ | ---------------------------- |
| `-h`   | Server host.                 |
| `-p`   | Port.                        |
| `-U`   | Database role.               |
| `-D`   | Backup destination.          |
| `-Fp`  | Plain format.                |
| `-Ft`  | Tar format.                  |
| `-Xs`  | Include WAL using streaming. |
| `-P`   | Show progress.               |

The backup role needs the appropriate replication and backup permissions, and the server must be configured to accept replication connections.

### **Physical backup characteristics**

Advantages:

- Efficient for large clusters.
- Suitable for standby initialization.
- Supports WAL-based recovery when combined with the required archived WAL.
- Preserves the physical cluster representation.

Limitations:

- Tied to a compatible PostgreSQL major-version environment.
- Requires proper WAL management.
- Restores the physical cluster rather than independently restoring arbitrary table objects.
- Needs enough storage and network capacity.

## **36.8 Continuous archiving**

Continuous archiving stores WAL segments in an external archive location.

This makes it possible to reconstruct database state from a base backup by replaying the required WAL.

Conceptually:

```
Base backup
    |
    v
WAL segment 1
    |
    v
WAL segment 2
    |
    v
WAL segment 3
    |
    v
Target recovery time
```

This supports point-in-time recovery.

### **Configure archiving**

Example configuration:

```
wal_level = replica

archive_mode = on

archive_command = 'test ! -f /archive/%f && cp %p /archive/%f'
```

This is an illustrative local-filesystem configuration, not a complete production archive implementation.

For production:

- Use reliable archive storage.
- Ensure archive commands fail when the archive copy is unsuccessful.
- Monitor archive failures.
- Prevent uncontrolled duplicate or overwritten files.
- Use secure permissions.
- Verify archived segments.
- Plan storage capacity and retention.
- Consider off-site or object-storage archival.

`archive_command` must be designed so that PostgreSQL receives a successful exit status only when the archive operation has succeeded.

### **WAL archive monitoring**

```sql
SELECT *
FROM pg_stat_archiver;
```

Monitor:

- Archived WAL count.
- Failed archive attempts.
- Last successful archive.
- Last failed archive.
- Archived WAL volume.
- Archive storage availability.

## **36.9 PITR — Point-in-Time Recovery**

Point-in-time recovery restores a database to a selected point using:

1. A valid base backup.
2. All required archived WAL.
3. A recovery target.

Possible targets include:

- Timestamp.
- Transaction identifier.
- Named restore point.
- Recovery target LSN.
- End-of-WAL position.

Example recovery configuration concept:

```
restore_command = 'cp /archive/%f %p'

recovery_target_time = '2026-11-19 10:30:00+05:45'

recovery_target_action = 'promote'
```

For PostgreSQL 12 and later, recovery configuration is normally supplied through `postgresql.conf` or an included configuration file, and a `recovery.signal` file indicates that archive recovery should start.

The standby/recovery documentation should be followed for the exact target-version procedure.

### **Recovery timeline**

```
10:00 Base backup
       |
10:05 WAL archived
       |
10:10 WAL archived
       |
10:15 WAL archived
       |
10:20 Incorrect data modification
       |
10:30 Current time

Recovery target: 10:18
```

A restore can recover to the requested historical point, assuming the base backup and required WAL are complete.

Official reference: [Continuous Archiving and PITR](https://www.postgresql.org/docs/18/continuous-archiving.html?utm_source=chatgpt.com).


## **36.10 Timeline management**

A timeline represents a particular WAL history branch.

After a database is recovered and promoted, it can begin a new timeline.

This is important when:

- Promoting standbys.
- Performing failover.
- Recovering from an older backup.
- Managing divergent recovery histories.

PostgreSQL records timeline information in timeline history files.

A recovery procedure must follow the correct timeline history to avoid replaying unrelated WAL histories.

## **36.11 Backup strategies**

| Strategy                  | Goal                                | Typical frequency                 |
| ------------------------- | ----------------------------------- | --------------------------------- |
| Logical dump              | Object-level recovery and migration | Daily or policy-driven            |
| Physical base backup      | Full-cluster recovery               | Daily or weekly according to RPO  |
| WAL archiving             | Fine-grained recovery               | Continuous                        |
| Cross-region archive copy | Disaster resilience                 | Continuous/asynchronous           |
| Restore test              | Validate recoverability             | Scheduled and after major changes |

A combination is often stronger than relying on only one method.

## **36.12 RPO and RTO**

These are important business-continuity metrics.

**RPO — Recovery Point Objective**

The maximum acceptable data-loss window.

Example:

```sql
RPO = 5 minutes
```

Means the recovery strategy should limit acknowledged-data loss to a maximum of five minutes under the stated disaster scenario.

**RTO — Recovery Time Objective**

The maximum acceptable time to restore service.

Example:

```sql
RTO = 30 minutes
```

These targets require architecture, operational procedures, adequate capacity, and tested recovery—not just database settings.

## **36.13 Backup security**

For financial systems:

- Encrypt backup data at rest.
- Encrypt backup transfers.
- Restrict backup access.
- Separate backup credentials from application credentials.
- Protect archive storage from deletion or modification.
- Maintain independent recovery credentials and documentation.
- Monitor backup completion.
- Verify checksums and manifests.
- Test actual restoration.
- Maintain off-site or cross-region copies.
- Include roles, permissions, and required configuration in the recovery plan.
- Define retention in accordance with operational and regulatory requirements.

Never rely on backup-job success alone as evidence of recoverability.

# **37. PostgreSQL replication and high availability**

Advanced production architecture

Replication is the process of maintaining copies of database data across multiple PostgreSQL instances.

Common objectives:

- High availability.
- Disaster recovery.
- Read scaling.
- Data distribution.
- Migration.
- Replication into analytical systems.
- Synchronization between systems.

PostgreSQL offers two major replication models:

1. Physical replication.
2. Logical replication.

## **37.1 Primary and standby architecture**

A common high-availability arrangement:

![](./assets/high_avail_cluster.jpg)


```
                  Applications
                       |
                       v
                  Primary DB
                       |
                  WAL stream
               +-------+-------+
               |               |
               v               v
           Standby 1        Standby 2
           Read-only        Read-only
```

The primary normally accepts writes.

Standbys receive and replay changes from the primary.

## **37.2 Physical replication**

Physical replication transfers WAL records from one PostgreSQL instance to another.

The standby replays those records to maintain a physical copy of the primary's database cluster.

Characteristics:

- Works at the database-cluster storage level.
- Replicates the whole cluster.
- Uses WAL shipping or streaming.
- Supports hot standby queries.
- Supports synchronous or asynchronous operation.
- Requires compatible PostgreSQL major-version environments.

### **37.3 Streaming replication**

In streaming replication, the standby continuously receives WAL from the primary instead of waiting for a complete WAL segment to be archived.

This can reduce replication delay.

PostgreSQL's documentation explains that streaming replication is asynchronous by default.


### **Configure the primary**

Illustrative configuration:

```
wal_level = replica

max_wal_senders = 10

max_replication_slots = 10

hot_standby = on
```

Some settings require a server restart.

Create a replication role:

```sql
CREATE ROLE replication_user
WITH LOGIN
REPLICATION
PASSWORD 'replace-with-managed-secret';
```

Production credentials should be generated and stored using appropriate secret-management facilities rather than embedded in scripts or committed configuration.

Configure authentication in `pg_hba.conf`:

```
hostssl replication replication_user \
    10.0.0.20/32 scram-sha-256
```

This is an illustrative rule for a standby host at a fixed address. Restrict replication connections to the specific standby network and configure TLS certificates appropriately.

### **37.4 Create the standby**

Use `pg_basebackup` to initialize the standby from the primary.

```
pg_basebackup \
    -h primary-db \
    -U replication_user \
    -D /var/lib/postgresql/standby \
    -R \
    -X stream \
    -P
```

The `-R` option writes standby connection configuration and creates the appropriate standby signal file for the target server version.

Start the standby through its normal service-management procedure.

### **37.5 Inspect replication**

On the primary:

```sql
SELECT
    pid,
    application_name,
    client_addr,
    state,
    sync_state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn
FROM pg_stat_replication;
```

Important states:

| State       | Meaning                                  |
| ----------- | ---------------------------------------- |
| `startup`   | Standby is starting.                     |
| `catchup`   | Standby is catching up with the primary. |
| `streaming` | WAL is being streamed.                   |

The query also exposes replication progress information.

### **37.6 Replication lag**

Replication lag describes the difference between the primary's progress and the standby's progress.

It can be examined using LSN differences.

For example:

```sql
SELECT
    application_name,

    pg_wal_lsn_diff(
        pg_current_wal_lsn(),
        replay_lsn
    ) AS replay_lag_bytes

FROM pg_stat_replication;
```

This is an approximate byte-distance measurement, not an exact user-visible replication delay.

Also monitor:

- Write lag.
- Flush lag.
- Replay lag.
- Standby connectivity.
- WAL generation rate.
- Standby disk throughput.
- Replication slot retention.

A byte lag of a particular size can represent very different time delays under different workload rates.

## **37.7 Asynchronous replication**

Asynchronous replication does not require the primary to wait for a standby to acknowledge every commit.

Advantages:

- Lower write latency.
- Better performance over slower networks.
- Standbys can catch up independently.

Disadvantages:

- A sudden primary failure can lose some recently acknowledged commits on an asynchronously replicated standby.
- Standby reads may return stale results.
- Failover requires a deliberate data-loss assessment.

### **37.8 Synchronous replication**

Synchronous replication introduces acknowledgement requirements for commits.

Example configuration concept:

```
synchronous_standby_names = 'FIRST 1 (standby1)'
```

The commit behavior is also affected by:

```
synchronous_commit = on
```

When configured appropriately, a transaction may wait for a synchronous standby to acknowledge its WAL write or flush before the primary acknowledges the commit.

The exact guarantee depends on the selected `synchronous_commit` mode.

### **Synchronous modes**

| Mode                  | Requirement                                                    |
| --------------------- | -------------------------------------------------------------- |
| `remote_write`        | Standby has written WAL to its operating-system storage layer. |
| `on` / `remote_flush` | Standby has flushed WAL to durable storage.                    |
| `remote_apply`        | Standby has replayed the WAL changes.                          |

Synchronous replication improves commit durability under specified failures, but can increase latency and reduce write availability when the required standby is unavailable.

A failover strategy must be designed alongside the synchronous acknowledgement policy.

## **37.9 Replication slots**

Replication slots prevent PostgreSQL from removing WAL that a connected or temporarily disconnected replication consumer still needs.

Inspect:

```sql
SELECT *
FROM pg_replication_slots;
```

Types include:

- Physical replication slots.
- Logical replication slots.

Important risk:

A replication slot that stops consuming WAL can cause retained WAL to grow significantly and exhaust storage.

Monitor:

- Slot activity.
- Restart LSN.
- Retained WAL size.
- Consumer progress.
- Slot invalidation state where applicable.

Replication slots are not a replacement for backup archives.

## **37.10 Hot standby**

A hot standby allows read-only queries while replaying WAL.

Useful for:

- Reporting.
- Read scaling.
- Analytics.
- Read-only application replicas.
- Disaster-recovery validation.

However:

- Long-running standby queries can conflict with WAL replay.
- Queries can be cancelled under recovery-conflict conditions.
- Standby lag can cause stale results.
- Replicated data is not automatically a suitable source of truth for all read-after-write workflows.

# **38. Logical replication**

Advanced data integration

Logical replication transmits logical data changes rather than maintaining an identical physical copy of the whole database cluster.

It allows more selective data replication.

Typical uses:

- Replicating selected tables.
- Database migrations.
- Data integration.
- Reporting systems.
- Selected cross-version migrations.
- Publishing operational data to downstream systems.

## **38.1 Logical replication architecture**

```
Publisher
    |
    | Tables and publications
    |
Logical decoding
    |
WAL
    |
    v
Logical Replication Stream
    |
    v
Subscriber
    |
    | Subscriptions
    |
Replicated tables
```

## **38.2 Publication**

A publication defines which changes can be published.

Example:

```sql
CREATE PUBLICATION payment_publication
FOR TABLE
    merchants,
    transactions;
```

A publication can include selected tables, subject to supported publication options.

## **38.3 Subscriber**

On the receiving PostgreSQL instance:

```sql
CREATE SUBSCRIPTION payment_subscription
CONNECTION
'host=publisher-db
 port=5432
 dbname=payment_platform
 user=replication_user
 password=replace-with-managed-secret'
PUBLICATION payment_publication;
```

This creates a subscription that starts receiving changes from the publisher.

The exact authentication approach should use appropriately secured credentials and TLS.

## **38.4 Logical replication concepts**

| Concept                 | Purpose                                     |
| ----------------------- | ------------------------------------------- |
| Publication             | Defines published changes.                  |
| Subscription            | Defines a receiver's subscription.          |
| Logical decoding        | Converts WAL activity into logical changes. |
| Replication slot        | Retains changes needed by the subscriber.   |
| Initial synchronization | Copies existing table contents.             |
| Apply worker            | Applies incoming logical changes.           |
| Publisher               | Source database.                            |
| Subscriber              | Destination database.                       |

## **38.5 Important limitations and design implications**

Logical replication should not be mistaken for a complete database-cloning mechanism.

Consider:

- Schema definitions must be managed separately.
- Indexes and constraints are not all created by the replication stream.
- DDL changes are not replicated as ordinary row-level changes.
- Sequence state needs separate consideration.
- Large objects have separate considerations.
- Conflicts can occur when both ends write overlapping data.
- Replica identity is important for updates and deletes.
- Replication lag must be monitored.
- Failover and subscriber resynchronization require operational procedures.

The PostgreSQL logical replication documentation describes these architectural boundaries. [Logical Replication documentation](https://www.postgresql.org/docs/18/logical-replication.html?utm_source=chatgpt.com).

## **38.6 Physical versus logical replication**

| Characteristic     | Physical                                         | Logical                                       |
| ------------------ | ------------------------------------------------ | --------------------------------------------- |
| Replication unit   | Cluster-level storage changes                    | Logical data changes                          |
| Selective tables   | No                                               | Yes                                           |
| Main mechanism     | WAL replay                                       | Logical decoding and apply                    |
| Readable standby   | Yes, hot standby                                 | Depends on subscriber use                     |
| Cross-version use  | Generally limited by major-version compatibility | Supports many migration/integration scenarios |
| Schema propagation | Through physical database changes                | Schema managed separately                     |
| Main applications  | HA, disaster recovery                            | Integration, migration, selective replication |

## **38.7 PostgreSQL 19 development note**

The PostgreSQL 19 release notes describe logical replication of sequence values and changes to dynamic enablement of logical replication. Because the available authoritative material still identified PostgreSQL 19 as RC 2, treat these as version-specific upcoming features until GA availability and final documentation are confirmed.

# **39. Failover and high availability design**

Replication is not the same as automatic high availability.

A standby server can maintain a copy of the primary, but the infrastructure still needs a mechanism for determining when to fail over, promoting the correct standby, redirecting clients, and preventing multiple primaries.

## **39.1 Failover lifecycle**

```
Primary operating normally
        |
        v
Primary becomes unavailable
        |
        v
Failure detection
        |
        v
Determine standby health and lag
        |
        v
Select eligible standby
        |
        v
Promote standby
        |
        v
Redirect application connections
        |
        v
Verify writes and service health
        |
        v
Rebuild previous primary as standby
```

## **39.2 Split-brain risk**

Split brain occurs when two database servers both accept writes as independent primaries when only one should be authoritative.

Consequences can include:

- Conflicting records.
- Divergent transaction histories.
- Incorrect reconciliation.
- Data loss during attempted convergence.
- Inconsistent application behavior.

Preventing split brain requires:

- Reliable primary-role control.
- Quorum or fencing where applicable.
- Coordinated failover.
- Controlled client routing.
- Monitoring of replication state.
- Clear recovery procedures.

## **39.3 High-availability tooling**

| Tool             | Purpose                                                        |
| ---------------- | -------------------------------------------------------------- |
| Patroni          | HA orchestration and PostgreSQL failover.                      |
| repmgr           | Replication and failover management.                           |
| pg_auto_failover | PostgreSQL high-availability orchestration.                    |
| PgBouncer        | Connection pooling, not itself an HA manager.                  |
| HAProxy          | Network routing and proxying.                                  |
| etcd             | Distributed coordination store used in some HA designs.        |
| Consul           | Service discovery and coordination in supported architectures. |
| Keepalived       | Virtual IP failover using VRRP.                                |

Documentation:

- [Patroni](https://patroni.readthedocs.io/?utm_source=chatgpt.com)
- [repmgr](https://www.repmgr.org/?utm_source=chatgpt.com)
- [pg_auto_failover](https://pg-auto-failover.readthedocs.io/?utm_source=chatgpt.com)

## **39.4 Read replicas and consistency**

A common application design:

```
Application
    |
    +---- Writes ----------> Primary
    |
    +---- Analytics reads -> Replica
    |
    +---- Reports ---------> Replica
```

However, after a successful write, a read sent immediately to an asynchronous replica may not yet see that change.

This is a read-after-write consistency problem.

Possible approaches:

- Route important post-write reads to the primary.
- Use appropriate synchronous replication.
- Track replay position and wait where suitable.
- Design application workflows to tolerate eventual consistency.

A critical financial workflow should never assume that any randomly selected read replica immediately reflects the primary's latest commit.

# **40. PostgreSQL security architecture**

Critical fintech engineering

Database security is implemented through multiple layers.

PostgreSQL provides mechanisms for:

- Authentication.
- Authorization.
- Role management.
- Object privileges.
- Row-level security.
- Connection encryption.
- Database auditing through suitable extensions and logging.
- Security-definer functions.
- Session controls.

These controls must work together with operating-system security, network security, application authorization, and key management.

## **40.1 Authentication versus authorization**

**Authentication**

Verifies the identity of a connecting database client.

Example:

```
Is this connection authenticated as payment_api?
```

**Authorization**

Determines what that role is allowed to do.

Example:

```
Can payment_api update transactions?
Can payment_api drop tables?
Can reporting_user view transaction information?
```

Authentication does not automatically grant permission to access all database objects.

## **40.2 PostgreSQL roles**

PostgreSQL uses roles as its core identity and privilege-management mechanism.

A role can represent:

- Individual users.
- Application identities.
- Service accounts.
- Groups of privileges.
- Administrative roles.

Create a login role:

```sql
CREATE ROLE payment_api
LOGIN
PASSWORD 'managed-secret';
```

Create a non-login role for permissions:

```sql
CREATE ROLE payment_read_write
NOLOGIN;
```

Grant membership:

```sql
GRANT payment_read_write TO payment_api;
```

This separates the application identity from the privileges assigned to it.

### **40.3 Role attributes**

Important role attributes:

| Attribute          | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| `LOGIN`            | Allows the role to authenticate as a connection role.  |
| `NOLOGIN`          | Prevents direct login.                                 |
| `SUPERUSER`        | Bypasses permission checks; extremely powerful.        |
| `CREATEDB`         | Allows database creation.                              |
| `CREATEROLE`       | Allows role administration within applicable limits.   |
| `REPLICATION`      | Allows replication connections and related operations. |
| `BYPASSRLS`        | Bypasses row-level security policies.                  |
| `INHERIT`          | Controls default privilege inheritance behavior.       |
| `CONNECTION LIMIT` | Sets a role-level connection limit.                    |

Official reference: [Role Attributes](https://www.postgresql.org/docs/18/role-attributes.html?utm_source=chatgpt.com).

**Best practice:** Application roles should not normally be superusers, database owners, or roles with unnecessary schema-alteration permissions.

## **40.4 Database privileges**

PostgreSQL provides privileges at multiple levels.

Examples:

```sql
GRANT CONNECT
ON DATABASE payment_platform
TO payment_api;
```

```sql
GRANT USAGE
ON SCHEMA payment
TO payment_api;
```

```sql
GRANT SELECT, INSERT, UPDATE
ON ALL TABLES IN SCHEMA payment
TO payment_api;
```

Grant sequence permissions where needed:

```sql
GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA payment
TO payment_api;
```

For future tables:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA payment
GRANT SELECT, INSERT, UPDATE
ON TABLES
TO payment_api;
```

Default privileges are associated with the role that creates future objects. This is an important operational detail when multiple migration or owner roles exist.

### **40.5 Least privilege**

A useful role design:

| Role               | Purpose                                                       |
| ------------------ | ------------------------------------------------------------- |
| `database_owner`   | Owns database objects and performs controlled administration. |
| `migration_role`   | Applies approved schema changes.                              |
| `payment_api`      | Performs required application operations.                     |
| `reporting_reader` | Read-only access to approved reporting data.                  |
| `backup_role`      | Performs required backup operations.                          |
| `replication_role` | Supports replication.                                         |
| `monitoring_role`  | Reads required monitoring views.                              |

Separate duties where practical.

## **40.6 Schema permissions**

A schema is not just a name prefix; its privileges control important object-access behavior.

```sql
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

This can be appropriate when application users should not create arbitrary objects in the public schema.

Review all schema creation privileges, ownership, search paths, and extension installation requirements before applying restrictions.

## **40.7 Row-Level Security (RLS)**

Important multi-tenant security concept

Row-Level Security allows policies to restrict which table rows a role may access or modify.

Example:

```sql
ALTER TABLE transactions
ENABLE ROW LEVEL SECURITY;
```

Create a policy:

```sql
CREATE POLICY merchant_transaction_policy
ON transactions
USING (
    merchant_id =
    current_setting('app.merchant_id', true)::BIGINT
)
WITH CHECK (
    merchant_id =
    current_setting('app.merchant_id', true)::BIGINT
);
```

This example assumes the application sets a transaction-local merchant context correctly.

Set it:

```sql
BEGIN;

SELECT set_config(
    'app.merchant_id',
    '1001',
    true
);

SELECT *
FROM transactions;

COMMIT;
```

The third argument to `set_config` requests a local setting whose value applies only for the current transaction.

### **RLS policy components**

| Component                   | Purpose                                                   |
| --------------------------- | --------------------------------------------------------- |
| `ENABLE ROW LEVEL SECURITY` | Enables RLS for a table.                                  |
| `USING`                     | Determines which existing rows are visible or targetable. |
| `WITH CHECK`                | Determines which new or updated row values are allowed.   |
| `FOR SELECT`                | Restricts read operations.                                |
| `FOR INSERT`                | Restricts insertion.                                      |
| `FOR UPDATE`                | Restricts updates.                                        |
| `FOR DELETE`                | Restricts deletion.                                       |
| `FOR ALL`                   | Applies to all supported commands.                        |

Example for a read-only merchant policy:

```sql
CREATE POLICY merchant_read_policy
ON transactions
FOR SELECT
TO payment_api
USING (
    merchant_id =
    current_setting('app.merchant_id', true)::BIGINT
);
```

### **40.8 RLS caveats**

RLS is a powerful additional security boundary, but it needs careful implementation.

Important considerations:

- Table owners normally bypass RLS unless `FORCE ROW LEVEL SECURITY` is applied.
- Superusers bypass RLS.
- Roles with `BYPASSRLS` bypass RLS.
- Security-definer functions can change the effective privilege context.
- Missing or incorrect application context can create security flaws.
- Connection pooling must not leak session-level context between tenants.
- Referential-integrity checks can operate outside the ordinary row-visibility behavior.
- RLS should not replace application authentication and authorization.

For multi-tenant financial software, use multiple layers of authorization rather than relying on a session variable alone.

## **40. PostgreSQL authentication and connection security**

### **40.1**`pg_hba.conf`

`pg_hba.conf` stands for PostgreSQL Host-Based Authentication configuration.

It determines which clients can connect, which databases and users they can access, and which authentication methods are permitted.

Inspect its location:

```sql
SHOW hba_file;
```

A simplified entry format:

```sql
TYPE  DATABASE  USER  ADDRESS  METHOD
```

Example:

```
# Local socket connections
local   all       postgres                  peer

# Application connection
hostssl payment_platform payment_api 10.0.0.0/24 scram-sha-256

# Reporting connection
hostssl payment_platform reporting   10.0.1.0/24 scram-sha-256

# Replication connection
hostssl replication replication_user 10.0.2.10/32 scram-sha-256
```

Important connection types:

| Type           | Meaning                                 |
| -------------- | --------------------------------------- |
| `local`        | Unix-domain socket.                     |
| `host`         | TCP/IP connection, with or without TLS. |
| `hostssl`      | TLS-encrypted TCP/IP connection.        |
| `hostnossl`    | TCP/IP connection without TLS.          |
| `hostgssenc`   | GSSAPI-encrypted TCP/IP connection.     |
| `hostnogssenc` | TCP/IP without GSSAPI encryption.       |

PostgreSQL evaluates matching authentication rules in order. The first matching rule is used; a failed authentication does not continue to a later rule.

### **40.2 Authentication methods**

| Method          | Purpose                                                                                   |
| --------------- | ----------------------------------------------------------------------------------------- |
| `trust`         | Allows connection without authentication; dangerous outside tightly controlled scenarios. |
| `reject`        | Explicitly rejects matching connections.                                                  |
| `peer`          | Uses operating-system identity for local connections on supported systems.                |
| `scram-sha-256` | Password-based challenge-response authentication.                                         |
| `md5`           | Legacy password authentication, deprecated.                                               |
| `cert`          | Client certificate authentication.                                                        |
| `ldap`          | LDAP-backed authentication.                                                               |
| `pam`           | Pluggable Authentication Modules.                                                         |
| `gss`           | GSSAPI authentication.                                                                    |
| `sspi`          | Windows security integration.                                                             |
| `oauth`         | OAuth-based authentication in supported versions and configurations.                      |

For normal password-based application authentication, SCRAM-SHA-256 is a sensible baseline.

The PostgreSQL 18 authentication documentation identifies MD5 password support as deprecated.

### **40.3 SCRAM**

SCRAM stands for Salted Challenge Response Authentication Mechanism.

It avoids sending a reusable plaintext password as the authentication response.

It uses:

- Salt.
- Iterated password derivation.
- Challenge-response.
- Authentication verification.

SCRAM does not replace transport encryption.

Use TLS in addition to password authentication.

## **40.4 TLS configuration**

PostgreSQL uses configuration parameters historically named `ssl`, even though modern deployments use TLS.

Server configuration:

```
ssl = on

ssl_cert_file = 'server.crt'

ssl_key_file = 'server.key'

ssl_ca_file = 'root.crt'
```

The server private key must have appropriate filesystem permissions.

Clients should validate the server identity.

### **40.5 Client TLS verification**

Example using a libpq-compatible connection string:

```
host=db.example.internal
port=5432
dbname=payment_platform
user=payment_api
sslmode=verify-full
sslrootcert=/etc/payment/certs/root.crt
```

Important TLS modes:

| Mode          | Behavior                                                                      |
| ------------- | ----------------------------------------------------------------------------- |
| `disable`     | No TLS.                                                                       |
| `allow`       | TLS if available, otherwise plaintext.                                        |
| `prefer`      | Prefer TLS but permit plaintext fallback.                                     |
| `require`     | Require encryption but does not generally provide full hostname verification. |
| `verify-ca`   | Verify certificate chain.                                                     |
| `verify-full` | Verify certificate chain and server hostname.                                 |

For secure remote database connections, `verify-full` is generally the preferred client setting when certificate infrastructure supports it.

The server configuration should also restrict remote access to the necessary network interfaces and authentication rules.


### **40.6 Client certificate authentication**

PostgreSQL can use client certificates as an additional identity-verification mechanism.

A `hostssl` entry can require and verify client certificates.

Example:

```
hostssl payment_platform payment_api 10.0.0.0/24 scram-sha-256 clientcert=verify-full
```

This combines certificate verification with password authentication.

Mutual TLS is particularly useful where database access must be restricted to managed application workloads.

## **40.7 Network exposure**

Inspect:

```sql
SHOW listen_addresses;

SHOW port;
```

Example configuration:

```
listen_addresses = '10.0.0.10'

port = 5432
```

Avoid exposing the database directly to the public internet.

A more appropriate architecture is:

```
Internet
   |
   v
Load Balancer / API Gateway
   |
   v
Backend Application
   |
   | Private network + TLS
   v
PostgreSQL
```

Apply network firewall restrictions in addition to PostgreSQL authentication.

## **40.8 Encryption at rest**

Database TLS protects data in transit. It does not automatically encrypt every database file at rest.

Common encryption approaches include:

- Encrypted storage volumes.
- Filesystem encryption.
- Managed cloud-database encryption.
- Backup encryption.
- Application-level field encryption.
- Hardware-backed key-management services.

For sensitive financial data, consider the complete lifecycle:

```
Application
    |
    v
Encryption / Tokenization
    |
    v
PostgreSQL
    |
    v
Encrypted storage
    |
    v
Encrypted backup
    |
    v
Controlled recovery
```

Encryption key management must be separated from ordinary application database access.

### **40.9**`pgcrypto`

PostgreSQL provides the `pgcrypto` extension for cryptographic operations.

```
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

It includes functions for:

- Hashing.
- HMAC.
- PGP encryption.
- Random byte generation.
- Password-related cryptographic functions.

For example:

```
SELECT digest(
    'hello',
    'sha256'
);
```

Important warning: PostgreSQL's `pgcrypto` documentation explicitly discourages raw encryption functions because of their limitations, including the lack of integrity checking.

cryptographic functions

For payment keys and regulated cryptographic operations, use a properly designed key-management architecture and approved cryptographic modules where applicable. Do not place master encryption keys directly in SQL statements or database configuration.

# **41. Database auditing and operational accountability**

Security controls should make it possible to establish:

- Who accessed a resource.
- Which operation was performed.
- When it occurred.
- Which records were affected.
- Whether it succeeded.
- Which administrative change enabled it.
- Whether the action was authorized.

PostgreSQL provides logging and extensibility mechanisms, but business-level auditing usually needs an application-level design as well.

## **41.1 PostgreSQL server logging**

Example configuration:

```
logging_collector = on

log_destination = 'stderr'

log_line_prefix = '%m [%p] %u@%d %r %a '

log_connections = on

log_disconnections = on

log_lock_waits = on

log_min_duration_statement = 1000
```

This example logs statements that exceed one second.

Tune the threshold according to actual requirements and volume.

Important parameters:

| Parameter                     | Purpose                                               |
| ----------------------------- | ----------------------------------------------------- |
| `logging_collector`           | Captures server log output.                           |
| `log_destination`             | Selects log destination.                              |
| `log_line_prefix`             | Adds context to entries.                              |
| `log_connections`             | Logs connection events.                               |
| `log_disconnections`          | Logs disconnect events.                               |
| `log_min_duration_statement`  | Logs statements exceeding the chosen duration.        |
| `log_lock_waits`              | Reports lock waits over the configured threshold.     |
| `log_statement`               | Controls statement logging.                           |
| `log_temp_files`              | Reports temporary files above a configured threshold. |
| `log_checkpoints`             | Logs checkpoint activity.                             |
| `log_autovacuum_min_duration` | Controls autovacuum operation logging.                |

### **41.2 Statement logging risks**

Logging all SQL statements can be useful for investigation, but it can also:

- Generate substantial log volume.
- Increase operational cost.
- Expose sensitive query parameters.
- Expose personal or financial information.
- Increase log-retention risk.

Use deliberate filtering, redaction, restricted access, and retention controls.

## **41.3 Auditing extensions**

An established option is `pgaudit`.

It provides configurable session and object audit logging.

Documentation: [pgAudit](https://github.com/pgaudit/pgaudit?utm_source=chatgpt.com).

Example configuration concept:

```
shared_preload_libraries = 'pgaudit'
```

Then install the extension in the database:

```sql
CREATE EXTENSION pgaudit;
```

The exact configuration must follow the installed extension and PostgreSQL version.

Audit logging should be tested to understand which operations produce records and which do not.

## **41.4 Application-level audit records**

Database server logs alone are not sufficient for understanding complete business transactions.

Create a business audit table:

```sql
CREATE TABLE audit_events (
    audit_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    actor_id BIGINT,

    action VARCHAR(100) NOT NULL,

    entity_type VARCHAR(100) NOT NULL,

    entity_id TEXT NOT NULL,

    correlation_id UUID,

    occurred_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    metadata JSONB
);
```

Example:

```sql
INSERT INTO audit_events (
    actor_id,
    action,
    entity_type,
    entity_id,
    correlation_id,
    metadata
)
VALUES (
    100,
    'MERCHANT_STATUS_CHANGED',
    'merchant',
    'M001',
    gen_random_uuid(),
    '{"old_status":"ACTIVE","new_status":"SUSPENDED"}'
);
```

For real systems, the correlation identifier should normally be passed from the initiating application request so that the entire workflow can be traced.

### **41.5 Audit log integrity**

Consider:

- Restricting updates and deletes.
- Separating audit writers from ordinary application roles.
- Recording actor and authorization context.
- Using append-only application APIs.
- Protecting audit backups.
- Recording time in a defined standard.
- Detecting administrative modifications.
- Ensuring audit events are committed consistently with the operation they describe.

A trigger or database constraint can help enforce some requirements, but neither by itself makes an audit table tamper-proof against superusers or privileged administrators.

For stronger integrity, export protected audit records to a separate security-controlled system.

# **42. PostgreSQL configuration and resource management**

Production database administration

PostgreSQL performance depends on appropriate configuration.

The correct configuration depends on:

- Available memory.
- CPU resources.
- Storage type.
- Application concurrency.
- Transaction rate.
- Query complexity.
- Connection count.
- Data volume.
- Recovery requirements.

Do not blindly copy another server's configuration.

## **42.1 Configuration files**

Important files:

| File                   | Purpose                                                 |
| ---------------------- | ------------------------------------------------------- |
| `postgresql.conf`      | Server configuration.                                   |
| `pg_hba.conf`          | Client authentication rules.                            |
| `pg_ident.conf`        | Username mapping for applicable authentication methods. |
| `postgresql.auto.conf` | Values written by `ALTER SYSTEM`.                       |

Inspect configuration file locations:

```sql
SHOW config_file;

SHOW hba_file;

SHOW ident_file;
```

Inspect effective configuration:

```sql
SHOW ALL;
```

Find configuration sources:

```sql
SELECT
    name,
    setting,
    source,
    sourcefile,
    sourceline
FROM pg_settings
WHERE name IN (
    'shared_buffers',
    'work_mem',
    'maintenance_work_mem',
    'max_connections',
    'effective_cache_size'
);
```

### **42.2 Configuration changes**

Temporary session setting:

```sql
SET work_mem = '16MB';
```

Role-specific setting:

```sql
ALTER ROLE payment_api
SET statement_timeout = '30s';
```

Database-specific setting:

```sql
ALTER DATABASE payment_platform
SET timezone = 'UTC';
```

Server-wide setting:

```sql
ALTER SYSTEM SET work_mem = '16MB';
```

Then reload where supported:

```sql
SELECT pg_reload_conf();
```

Some parameters require a server restart.

Check:

```sql
SELECT
    name,
    setting,
    context,
    pending_restart
FROM pg_settings
WHERE pending_restart;
```

Always review parameter context before assuming that a reload is sufficient.

## **42.3 Memory configuration**

Important memory settings:

| Parameter              | Purpose                                                  |
| ---------------------- | -------------------------------------------------------- |
| `shared_buffers`       | Shared buffer cache.                                     |
| `work_mem`             | Memory limit basis for query operations.                 |
| `maintenance_work_mem` | Memory for operations such as vacuum and index creation. |
| `autovacuum_work_mem`  | Autovacuum worker memory, when separately configured.    |
| `effective_cache_size` | Planner estimate of cache available to PostgreSQL.       |
| `temp_buffers`         | Temporary-table buffer cache.                            |
| `hash_mem_multiplier`  | Multiplier used for hash operation memory.               |

### **Shared buffers**

```
shared_buffers = 4GB
```

This is only an example.

The official documentation suggests approximately 25% of system memory as a reasonable starting point on a dedicated database machine with sufficient RAM, while emphasizing workload-specific tuning.

### **Work memory**

```
work_mem = 16MB
```

Used by operations including:

- Sorts.
- Hash joins.
- Hash aggregates.
- Some other executor operations.

An important detail: `work_mem` is not a simple per-server global limit.

A query can execute multiple memory-consuming operations, and multiple sessions can run concurrently.

For example:

```
50 concurrent sessions
       |
       +---- Each runs a query
                    |
                    +---- Multiple sort/hash operations
```

Setting `work_mem` too high can cause memory exhaustion.

A safer approach is to estimate concurrency, query shape, and memory needs and measure real workloads.

### **Maintenance work memory**

```
maintenance_work_mem = 512MB
```

This affects operations such as:

- Creating indexes.
- Vacuuming.
- Adding foreign keys.

It can also affect parallel maintenance behavior.

### **Effective cache size**

```
effective_cache_size = 12GB
```

This is a planner estimate, not an actual memory allocation.

It helps the planner estimate the likelihood that data pages are cached in PostgreSQL and operating-system memory.

## **42.4 Connection management**

Important parameters:

```
max_connections = 200

superuser_reserved_connections = 3
```

Each PostgreSQL connection consumes resources.

Increasing `max_connections` indiscriminately can reduce performance and increase memory pressure.

This is why connection pooling is important.

## **42.5 Timeouts**

Useful connection and query controls:

```
statement_timeout = '30s'

lock_timeout = '5s'

idle_in_transaction_session_timeout = '60s'

idle_session_timeout = '30min'
```

Meanings:

| Setting                               | Purpose                                       |
| ------------------------------------- | --------------------------------------------- |
| `statement_timeout`                   | Limits statement execution time.              |
| `lock_timeout`                        | Limits time waiting to acquire a lock.        |
| `idle_in_transaction_session_timeout` | Terminates sessions idle inside transactions. |
| `idle_session_timeout`                | Controls idle session termination.            |

Be cautious with global settings because reporting jobs, migrations, and maintenance tasks may legitimately need longer durations.

Per-role or per-database settings can be more appropriate.

## **42.6 I/O and storage configuration**

Important settings include:

```
effective_io_concurrency = 200

maintenance_io_concurrency = 10

random_page_cost = 1.1

seq_page_cost = 1.0
```

These values are examples, not universally correct defaults.

They influence the planner's cost model and can affect plan selection.

Tune using actual storage characteristics and query measurements.

## **42.7 Configuration inspection**

Useful commands:

```sql
SHOW shared_buffers;

SHOW work_mem;

SHOW maintenance_work_mem;

SHOW max_connections;

SHOW effective_cache_size;

SHOW max_wal_size;

SHOW checkpoint_timeout;
```

A database configuration should be version-controlled, reviewed, tested, and deployed consistently rather than changed manually without tracking.

# **43. PostgreSQL partitioning**

Advanced data engineering

Partitioning splits a large logical table into multiple physical child tables.

Applications continue querying the parent table.

PostgreSQL can eliminate partitions that cannot satisfy a query's partition condition. This is known as partition pruning.

## **43.1 Why partition?**

Consider a transaction table containing hundreds of millions of rows.

Potential benefits of partitioning:

- Smaller individual indexes.
- Partition pruning.
- Faster bulk retention operations.
- More manageable large tables.
- Independent partition maintenance.
- Better data lifecycle management.

Partitioning does not automatically make queries faster. Its usefulness depends on workload and schema design.

PostgreSQL's official documentation explicitly warns that poor partitioning choices can hurt query planning and execution.


## **43.2 Partitioning methods**

| Method | Description                                   | Suitable use                         |
| ------ | --------------------------------------------- | ------------------------------------ |
| RANGE  | Values fall into defined intervals.           | Date and time data.                  |
| LIST   | Rows belong to discrete values.               | Regions or fixed categories.         |
| HASH   | Rows are distributed through a hash function. | Even distribution across partitions. |

## **43.3 Range partitioning**

Example: transaction history partitioned monthly.

```sql
CREATE TABLE transactions (
    transaction_id BIGINT NOT NULL,

    merchant_id BIGINT NOT NULL,

    amount BIGINT NOT NULL,

    status TEXT NOT NULL,

    created_at TIMESTAMPTZ NOT NULL,

    PRIMARY KEY (
        transaction_id,
        created_at
    )
)
PARTITION BY RANGE (created_at);
```

Create monthly partitions:

```sql
CREATE TABLE transactions_2026_11
PARTITION OF transactions
FOR VALUES FROM (
    '2026-11-01 00:00:00+00'
)
TO (
    '2026-12-01 00:00:00+00'
);
```

```sql
CREATE TABLE transactions_2026_12
PARTITION OF transactions
FOR VALUES FROM (
    '2026-12-01 00:00:00+00'
)
TO (
    '2027-01-01 00:00:00+00'
);
```

The lower bound is inclusive and the upper bound is exclusive.

### **43.4 Partition pruning**

Query:

```sql
SELECT *
FROM transactions
WHERE created_at >= '2026-11-01 00:00:00+00'
  AND created_at < '2026-12-01 00:00:00+00';
```

PostgreSQL may scan only the relevant November partition.

Check with:

```sql
EXPLAIN
SELECT *
FROM t ransactions
WHERE created_at >= '2026-11-01 00:00:00+00'
  AND created_at < '2026-12-01 00:00:00+00';
```

## **43.5 List partitioning**

```sql
CREATE TABLE device_events (
    event_id BIGINT NOT NULL,
    device_region TEXT NOT NULL,
    payload JSONB,
    created_at TIMESTAMPTZ NOT NULL
)
PARTITION BY LIST (device_region);
```

Partitions:

```sql
CREATE TABLE device_events_north
PARTITION OF device_events
FOR VALUES IN ('NORTH');
```

```sql
CREATE TABLE device_events_south
PARTITION OF device_events
FOR VALUES IN ('SOUTH');
```

## **43.6 Hash partitioning**

```sql
CREATE TABLE terminal_events (
    event_id BIGINT NOT NULL,
    terminal_id BIGINT NOT NULL,
    payload JSONB
)
PARTITION BY HASH (terminal_id);
```

Create partitions:

```sql
CREATE TABLE terminal_events_p0
PARTITION OF terminal_events
FOR VALUES WITH (
    MODULUS 4,
    REMAINDER 0
);
```

Repeat for remainders 1, 2, and 3.

Hash partitioning is useful for distributing a large relation across partitions when range-oriented access is not the primary goal.

## **43.7 Partition maintenance**

Important operations:

- Create new partitions.
- Attach existing partitions.
- Detach partitions.
- Drop old partitions.
- Archive historical data.
- Analyze partitions.
- Monitor partition sizes.
- Plan indexes on child partitions.

Example:

```sql
ALTER TABLE transactions
DETACH PARTITION transactions_2025_01;
```

For suitable retention requirements, dropping or detaching an entire historical partition can be substantially more efficient than deleting millions of individual records.

## **43.8 Partitioning limitations and design principles**

- Choose the partition key based on query patterns and data lifecycle.
- Avoid excessive partition counts.
- Understand primary-key and unique-constraint restrictions across partition keys.
- Plan for partition creation ahead of incoming data.
- Handle missing-partition failures.
- Understand lock requirements for partition maintenance.
- Monitor planner overhead.
- Do not partition merely because a table is large.

For transaction systems, partitioning by transaction creation or settlement date is often worth evaluating, but the choice depends on retention, uniqueness requirements, and common query patterns.

# **44. Connection pooling and connection management**

Essential production engineering

Connection pooling is the practice of reusing database connections instead of creating a new PostgreSQL connection for every application operation.

It is particularly important because PostgreSQL commonly creates a backend process for each active connection.

## **44.1 Why connection pooling matters**

Imagine:

```
Application instances: 20

Requests per second: 2,000

Database connections without pooling:
Potentially thousands of connection attempts
```

Opening a PostgreSQL connection involves:

- Network setup.
- Authentication.
- Backend process handling.
- Session initialization.
- Resource allocation.

Repeated connection establishment creates unnecessary overhead.

## **44.2 Connection pool architecture**

**Application workers**

HTTP handlers · Background jobs · Services

**Connection pool**

Acquire · Reuse · Release · Timeout · Health checks

Connection 1

Connection 2

Connection 3

**PostgreSQL server**

Multiple application requests reuse a bounded set of physical connections.

## **44.3 Pooling approaches**

**Application-side pooling**

The application's database library maintains and reuses connections.

**External pooling**

A dedicated service such as PgBouncer manages connections between application clients and PostgreSQL.

## **44.4 PgBouncer**


Lightweight PostgreSQL connection pooler designed to reduce direct connection pressure on PostgreSQL servers.

[Official documentation](https://www.pgbouncer.org/?utm_source=chatgpt.com).

PgBouncer supports three major pooling modes.

| Mode                | Connection assignment                                                                                    |
| ------------------- | -------------------------------------------------------------------------------------------------------- |
| Session pooling     | Server connection is assigned for the client session.                                                    |
| Transaction pooling | Server connection is assigned for a transaction.                                                         |
| Statement pooling   | Server connection is assigned for an individual statement, with multi-statement transactions prohibited. |

### **Session pooling**

```
Client A → Server Connection 1
Client B → Server Connection 2
```

The server connection remains assigned while the client session is active.

This is compatible with most session-oriented PostgreSQL behavior.

### **Transaction pooling**

```
Client A ─┐
          ├── Shared Server Connections
Client B ─┤
Client C ─┘
```

A server connection is assigned for the duration of a transaction and returned to the pool after the transaction ends.

This can substantially reduce the number of PostgreSQL backend connections.

However, session state cannot be assumed to persist between transactions.

### **Statement pooling**

Connections are assigned for individual statements.

This mode is restrictive and is unsuitable for conventional applications that require multi-statement transaction boundaries.

## **44.5 Transaction pooling limitations**

Some features depend on persistent session state.

Potential incompatibilities include:

- Session-level `SET`.
- Session-level advisory locks.
- Session-persistent temporary tables.
- `LISTEN`.
- Session-oriented cursors.
- Certain prepared-statement usage patterns.
- Session-specific database settings.

PgBouncer has added prepared-statement support for transaction pooling under appropriate configuration, including `max_prepared_statements`.


Before selecting transaction pooling, validate the entire application's database behavior.

## **44.6 Connection pool sizing**

Important PgBouncer configuration parameters include:

```
pool_mode = transaction

max_client_conn = 1000

default_pool_size = 30

reserve_pool_size = 10

reserve_pool_timeout = 5
```

These are illustrative settings, not recommended universal values.

Consider:

- Application worker count.
- Number of application instances.
- Database CPU.
- Transaction duration.
- Query concurrency.
- Background jobs.
- Administrative connections.
- Failover requirements.

The application pool size and PgBouncer server pool size must be coordinated.

Avoid multiplying independent pool sizes until PostgreSQL receives an excessive number of connections.

## **44.7 Pool metrics**

Monitor:

- Client connections.
- Server connections.
- Active server connections.
- Idle server connections.
- Waiting clients.
- Pool wait time.
- Connection acquisition failures.
- Connection lifetime.
- Transaction duration.

A pool can itself become a bottleneck if every application request waits for the same small connection set.

# **45. PostgreSQL monitoring and observability**

Essential production engineering

A database can be operationally available while performing poorly.

For example:

- Queries take too long.
- Locks accumulate.
- Replication falls behind.
- Disk space approaches exhaustion.
- Autovacuum cannot keep up.
- Connections remain idle inside transactions.
- WAL storage grows uncontrollably.

Database monitoring needs to identify these conditions before they become incidents.

## **45.1 Monitoring categories**

| Category     | Important metrics                               |
| ------------ | ----------------------------------------------- |
| Availability | Server health and connection success.           |
| Performance  | Query execution time, throughput, latency.      |
| Connections  | Active, idle, waiting, failed connections.      |
| Transactions | Commits, rollbacks, transaction duration.       |
| Locks        | Blocked sessions and deadlocks.                 |
| Storage      | Table, index, WAL, and disk sizes.              |
| Memory       | Buffer usage and operating-system pressure.     |
| I/O          | Reads, writes, latency, and cache behavior.     |
| Vacuum       | Dead tuples and autovacuum activity.            |
| Replication  | WAL lag, replay progress, slot retention.       |
| Backups      | Backup completion and restore validation.       |
| Security     | Authentication failures and privileged actions. |

## **45.2 pg_stat_activity**

This is one of the most useful operational views.

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    backend_start,
    xact_start,
    query_start,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity;
```

It gives information about active sessions and their current status.

## **45.3 pg_stat_database**

```sql
SELECT
    datname,
    numbackends,
    xact_commit,
    xact_rollback,
    blks_read,
    blks_hit,
    tup_returned,
    tup_fetched,
    tup_inserted,
    tup_updated,
    tup_deleted,
    deadlocks
FROM pg_stat_database;
```

This helps evaluate database-level activity.

Be careful when comparing cumulative counters across restarts and statistics resets.

## **45.4 pg_stat_user_tables**

```sql
SELECT
    relname,
    seq_scan,
    seq_tup_read,
    idx_scan,
    idx_tup_fetch,
    n_live_tup,
    n_dead_tup,
    last_autovacuum,
    last_autoanalyze
FROM pg_stat_user_tables;
```

This helps investigate access patterns and table maintenance.

## **45.5 pg_stat_statements**

Highly recommended extension

`pg_stat_statements` tracks planning and execution statistics for SQL statements.

It is particularly useful for identifying the database's most expensive query patterns.

Enable it through the shared preload configuration:

```
shared_preload_libraries = 'pg_stat_statements'
```

Restart PostgreSQL as required.

Install in a database:

```sql
CREATE EXTENSION pg_stat_statements;
```

Inspect high total execution time:

```sql
SELECT
    queryid,
    calls,
    total_exec_time,
    mean_exec_time,
    rows,
    shared_blks_hit,
    shared_blks_read,
    temp_blks_written,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

Identify statements with high average execution time:

```sql
SELECT
    calls,
    mean_exec_time,
    max_exec_time,
    total_exec_time,
    query
FROM pg_stat_statements
WHERE calls > 10
ORDER BY mean_exec_time DESC
LIMIT 20;
```

The statistics help prioritize optimization efforts.

They should be interpreted against the query workload, not as an absolute measure of query quality.

## **45.6 Connection monitoring**

```sql
SELECT
    datname,
    usename,
    state,
    COUNT(*) AS connections
FROM pg_stat_activity
GROUP BY
    datname,
    usename,
    state
ORDER BY connections DESC;
```

Inspect connection utilization:

```sql
SELECT
    COUNT(*) AS total_connections,
    COUNT(*) FILTER (
        WHERE state = 'active'
    ) AS active_connections,
    COUNT(*) FILTER (
        WHERE state = 'idle'
    ) AS idle_connections,
    COUNT(*) FILTER (
        WHERE state = 'idle in transaction'
    ) AS idle_in_transaction
FROM pg_stat_activity;
```

## **45.7 Lock monitoring**

```sql
SELECT
    blocked.pid AS blocked_pid,

    blocked.query AS blocked_query,

    blocking.pid AS blocking_pid,

    blocking.query AS blocking_query

FROM pg_stat_activity blocked

JOIN pg_locks blocked_locks
    ON blocked.pid = blocked_locks.pid

JOIN pg_locks blocking_locks
    ON blocked_locks.locktype = blocking_locks.locktype
    AND blocked_locks.database
        IS NOT DISTINCT FROM blocking_locks.database
    AND blocked_locks.relation
        IS NOT DISTINCT FROM blocking_locks.relation
    AND blocked_locks.page
        IS NOT DISTINCT FROM blocking_locks.page
    AND blocked_locks.tuple
        IS NOT DISTINCT FROM blocking_locks.tuple
    AND blocked_locks.virtualxid
        IS NOT DISTINCT FROM blocking_locks.virtualxid
    AND blocked_locks.transactionid
        IS NOT DISTINCT FROM blocking_locks.transactionid
    AND blocked_locks.classid
        IS NOT DISTINCT FROM blocking_locks.classid
    AND blocked_locks.objid
        IS NOT DISTINCT FROM blocking_locks.objid
    AND blocked_locks.objsubid
        IS NOT DISTINCT FROM blocking_locks.objsubid
    AND blocked_locks.pid <> blocking_locks.pid

JOIN pg_stat_activity blocking
    ON blocking.pid = blocking_locks.pid

WHERE
    NOT blocked_locks.granted
    AND blocking_locks.granted;
```

This is an educational lock-relationship query. For operational diagnosis, also consult `pg_blocking_pids()` and the full lock modes, because lock matching is more nuanced than comparing selected fields alone.

A more direct investigation:

```sql
SELECT
    pid,
    pg_blocking_pids(pid) AS blocking_pids,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

## **45.8 Deadlock monitoring**

```sql
SHOW deadlock_timeout;
```

Server configuration can enable lock-wait and deadlock-related logging.

Inspect:

```sql
SELECT
    datname,
    deadlocks
FROM pg_stat_database;
```

Repeated deadlocks often indicate inconsistent resource-lock ordering or excessively complicated transaction workflows.

## **45.9 Database and index sizes**

Database size:

```sql
SELECT
    pg_database.datname,
    pg_size_pretty(
        pg_database_size(pg_database.datname)
    )
FROM pg_database;
```

Table size:

```sql
SELECT
    relname,
    pg_size_pretty(
        pg_total_relation_size(relid)
    ) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

Total relation size includes the table and its related storage components, including indexes and TOAST storage.

## **45.10 Prometheus monitoring**

For your existing Grafana and Prometheus knowledge, PostgreSQL can be integrated using a database metrics exporter.

A common option is `postgres_exporter`.

Conceptual monitoring architecture:

```
PostgreSQL Server
      |
      v
postgres_exporter
      |
      v
Prometheus
      |
      v
Grafana
      |
      v
Monitoring Dashboards
```

Useful dashboard metrics:

- Connections.
- Transactions per second.
- Query throughput.
- Database size.
- Cache hit ratios.
- Replication lag.
- Deadlocks.
- Locks.
- WAL generation.
- Checkpoint activity.
- Vacuum activity.
- Disk usage.

Use a dedicated monitoring role with restricted permissions.

Do not use a PostgreSQL superuser for routine monitoring.

PostgreSQL's cumulative statistics system exposes views used by monitoring systems, with the caveat that accumulated metrics can lag current activity.


# **46. PostgreSQL partitioning, indexing, and query strategy together**

These mechanisms should not be treated as independent optimization switches.

Consider a high-volume transaction table.

```sql
CREATE TABLE transactions (
    transaction_id UUID NOT NULL,

    merchant_id BIGINT NOT NULL,

    amount BIGINT NOT NULL,

    status TEXT NOT NULL,

    created_at TIMESTAMPTZ NOT NULL,

    PRIMARY KEY (
        transaction_id,
        created_at
    )
)
PARTITION BY RANGE (created_at);
```

A realistic reporting query:

```sql
SELECT
    merchant_id,
    COUNT(*) AS total_transactions,
    SUM(amount) AS total_amount
FROM transactions
WHERE created_at >= '2026-11-01 00:00:00+00'
  AND created_at < '2026-12-01 00:00:00+00'
  AND status = 'SUCCESS'
GROUP BY merchant_id;
```

Potential supporting index:

```sql
CREATE INDEX idx_transactions_status_merchant
ON transactions(status, merchant_id);
```

Alternatively, an index on `(merchant_id, created_at)` may be more useful for merchant-specific chronological queries.

A partial index could also be considered:

```sql
CREATE INDEX idx_success_transactions_merchant
ON transactions(merchant_id, created_at)
WHERE status = 'SUCCESS';
```

Which index is best depends on:

- Number of matching merchants.
- Status distribution.
- Query selectivity.
- Partition pruning.
- Reporting frequency.
- Update workload.
- Cache characteristics.

A query plan and representative benchmark should determine the final choice.

# **47. PostgreSQL extensions**

Ecosystem reference

PostgreSQL extensions add functionality beyond the built-in database engine.

An extension can provide:

- New data types.
- New functions.
- New operators.
- New index methods.
- Additional query functionality.
- Monitoring.
- Search.
- Geospatial functionality.
- Cryptographic operations.

Inspect installed extensions:

```sql
SELECT
    extname,
    extversion
FROM pg_extension;
```

Create an extension:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

Remove an extension:

```sql
DROP EXTENSION pgcrypto;
```

Dropping an extension can remove dependent objects. Review dependencies and migration impact before doing so.

## **47.1 Important PostgreSQL extensions**

| Extension            | Purpose                                                 |
| -------------------- | ------------------------------------------------------- |
| `pg_stat_statements` | Query performance statistics.                           |
| `pgcrypto`           | Cryptographic functions.                                |
| `uuid-ossp`          | UUID generation functions.                              |
| `pg_trgm`            | Trigram similarity and indexing.                        |
| `hstore`             | Key-value storage type.                                 |
| `btree_gist`         | B-tree-like operators with GiST.                        |
| `postgis`            | Geospatial database functionality.                      |
| `citext`             | Case-insensitive text data type.                        |
| `tablefunc`          | Table-oriented transformations such as crosstab.        |
| `dblink`             | Remote PostgreSQL connections.                          |
| `postgres_fdw`       | Foreign PostgreSQL data access.                         |
| `pg_buffercache`     | Inspect shared buffer contents.                         |
| `pg_visibility`      | Inspect visibility-map information.                     |
| `pgstattuple`        | Inspect tuple and relation statistics.                  |
| `auto_explain`       | Automatically log execution plans for selected queries. |
| `pg_repack`          | Reorganize tables with reduced ordinary blocking.       |
| `pgvector`           | Vector data type and similarity search.                 |

Extension availability depends on the installation, operating system, managed database provider, and PostgreSQL version.

## **47.2 PostGIS**

**PostGIS — Geospatial database extension**

Adds spatial data types, spatial indexes, and spatial operations.

[PostGIS documentation](https://postgis.net/documentation/?utm_source=chatgpt.com).

PostGIS is relevant to:

- Merchant locations.
- Terminal locations.
- Geographic service areas.
- Route analysis.
- Location-based reporting.
- IoT device tracking.

Example:

```sql
CREATE EXTENSION postgis;
```

A location column:

```sql
CREATE TABLE merchant_locations (
    merchant_id BIGINT PRIMARY KEY,

    location GEOGRAPHY(Point, 4326)
);
```

Insert a point:

```sql
INSERT INTO merchant_locations
VALUES (
    1,
    ST_SetSRID(
        ST_MakePoint(85.3240, 27.7172),
        4326
    )::geography
);
```

Note that the coordinate ordering is longitude, latitude.

Calculate distance:

```sql
SELECT
    merchant_id,

    ST_Distance(
        location,
        ST_SetSRID(
            ST_MakePoint(85.3200, 27.7100),
            4326
        )::geography
    ) AS distance_meters

FROM merchant_locations;
```

Spatial index:

```sql
CREATE INDEX idx_merchant_locations_gist
ON merchant_locations
USING GIST(location);
```

## **47.3 pgvector**

**pgvector — Vector similarity search**

Stores numerical embeddings and supports nearest-neighbor search.

[pgvector documentation](https://github.com/pgvector/pgvector?utm_source=chatgpt.com).

A vector is a multidimensional numerical representation of an object.

Examples:

- Text embeddings.
- Images.
- Document embeddings.
- Semantic representations.
- Recommendation features.

Example:

```sql
CREATE EXTENSION vector;
```

Create a table:

```sql
CREATE TABLE documents (
    document_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    content TEXT,

    embedding VECTOR(3)
);
```

Insert:

```sql
INSERT INTO documents (
    content,
    embedding
)
VALUES (
    'PostgreSQL database architecture',
    '[0.1, 0.2, 0.3]'
);
```

Similarity search:

```sql
SELECT
    document_id,
    content
FROM documents
ORDER BY embedding <-> '[0.1, 0.2, 0.25]'
LIMIT 5;
```

For actual semantic-search deployments, vector dimensions, distance metric, indexing method, recall, and embedding model version should be selected deliberately.

## **47.4 TimescaleDB**

**TimescaleDB — Time-series data platform**

Extends PostgreSQL capabilities for time-series and analytical workloads.

[Timescale documentation](https://docs.timescale.com/?utm_source=chatgpt.com).

Applications:

- IoT telemetry.
- Energy consumption.
- Device monitoring.
- Operational metrics.
- Financial time-series analysis.
- Time-based aggregation.

Typical capabilities include time-oriented partitioning, data lifecycle controls, and specialized analytical features.

TimescaleDB is an extension/platform choice, not a substitute for understanding PostgreSQL's own partitioning and storage mechanisms.

## **47.5 FDW — Foreign Data Wrappers**

Foreign Data Wrappers allow PostgreSQL to access external data sources through a common interface.

Example:

```sql
CREATE EXTENSION postgres_fdw;
```

Create a server:

```sql
CREATE SERVER remote_database
FOREIGN DATA WRAPPER postgres_fdw
OPTIONS (
    host 'remote-db',
    dbname 'analytics',
    port '5432'
);
```

Create a user mapping:

```sql
CREATE USER MAPPING FOR payment_api
SERVER remote_database
OPTIONS (
    user 'remote_reader',
    password 'managed-secret'
);
```

Import or define foreign tables and query them as external relations.

Potential applications:

- Federated queries.
- Data integration.
- Reporting.
- Cross-database access.

FDW should not be treated as a universal replacement for ETL, replication, or distributed transaction management.

# **48. PostgreSQL migrations and schema evolution**

Essential application engineering

Database schemas change throughout an application's lifetime.

Migrations record and apply those changes in a controlled sequence.

Typical changes:

- Create tables.
- Add columns.
- Add indexes.
- Change constraints.
- Rename fields.
- Backfill data.
- Split tables.
- Create new relationships.
- Remove deprecated objects.

## **48.1 Why migrations matter**

Suppose an application evolves:

```
Version 1
    |
    | Add merchant email
    v
Version 2
    |
    | Introduce merchant status
    v
Version 3
    |
    | Normalize terminal data
    v
Version 4
```

Without migration history, environments may end up with different schemas.

Migrations make schema evolution explicit and reproducible.

## **48.2 Migration principles**

- Keep migrations under version control.
- Use sequential identifiers.
- Test migrations against representative data.
- Separate schema changes from large data backfills when necessary.
- Plan rollback or forward-recovery procedures.
- Understand locking and rewrite behavior.
- Avoid long blocking migrations on large tables.
- Keep deployment and schema compatibility coordinated.

## **48.3 Expand-and-contract migration**

This is a useful deployment strategy for systems that cannot afford a long maintenance window.

Suppose a column is being renamed:

```
old_column → new_column
```

Instead of immediately renaming the column:

**Phase 1 — Expand**

Add the new column.

```sql
ALTER TABLE merchants
ADD COLUMN display_name_new TEXT;
```

**Phase 2 — Dual compatibility**

Deploy application code that can read the new column and temporarily writes both fields.

**Phase 3 — Backfill**

```sql
UPDATE merchants
SET display_name_new = merchant_name
WHERE display_name_new IS NULL;
```

For a very large table, perform a bounded, resumable backfill rather than one massive update.

**Phase 4 — Switch reads**

Deploy code that reads from the new column.

**Phase 5 — Contract**

After all old application instances and integrations have stopped relying on the old column, remove it through a separately reviewed migration.

This process is useful for blue-green deployments and rolling application releases.

## **48.4 Migration tools**

| Tool              | Ecosystem                                 |
| ----------------- | ----------------------------------------- |
| Django Migrations | Django                                    |
| Alembic           | SQLAlchemy                                |
| Flyway            | Multi-language/database migration tooling |
| Liquibase         | Database migration and change management  |
| SQLx Migrate      | Rust SQLx                                 |
| Diesel Migrations | Rust Diesel                               |
| Sqitch            | Database change management                |
| dbmate            | Database migration tool                   |

### **Django migration example**

```
python manage.py makemigrations

python manage.py migrate

python manage.py showmigrations
```

### **Alembic example**

```
alembic revision --autogenerate -m "create_transactions"

alembic upgrade head

alembic downgrade -1
```

### **SQLx example**

```
sqlx migrate add create_transactions

sqlx migrate run
```

Migration rollback support and correctness vary by operation. Some database changes cannot be safely or cheaply reversed, so forward-fix procedures should be planned as well.

# **49. PostgreSQL integration with Python**

Your Python ecosystem includes Django, Django REST Framework, Flask, and the broader data-science stack.

PostgreSQL commonly serves as the primary relational storage system for these applications.

## **49.1 Python PostgreSQL drivers**

| Driver       | Purpose                                |
| ------------ | -------------------------------------- |
| Psycopg 3    | Modern PostgreSQL adapter.             |
| Psycopg 2    | Established legacy PostgreSQL adapter. |
| asyncpg      | Async PostgreSQL driver.               |
| pg8000       | Pure-Python PostgreSQL driver.         |
| psycopg-pool | Connection pooling for Psycopg.        |

For new Python development, Psycopg 3 is an important driver to understand.

Documentation: [Psycopg 3 documentation](https://www.psycopg.org/psycopg3/docs/?utm_source=chatgpt.com).

## **49.2 Psycopg example**

Install:

```
python -m pip install "psycopg[binary,pool]"
```

Basic connection:

```py
import psycopgconnection = psycopg.connect(    "host=localhost "    "port=5432 "    "dbname=payment_platform "    "user=payment_api "    "password=managed-secret "    "sslmode=verify-full")try:    with connection.cursor() as cursor:        cursor.execute(            """            SELECT                transaction_id,                amount,                status            FROM transactions            WHERE merchant_id = %s            """,            (1001,),        )        records = cursor.fetchall()        print(records)    connection.commit()finally:    connection.close()
```

This illustrates parameterized SQL.

Psycopg placeholders use `%s`, regardless of the actual Python argument type.

Do not interpolate external values into SQL strings.

### **49.3 Transaction handling in Psycopg**

Psycopg connection context management can be used to manage transactions and connection lifecycle.

```py
import psycopgwith psycopg.connect(    "dbname=payment_platform "    "user=payment_api "    "host=localhost") as connection:    with connection.cursor() as cursor:        cursor.execute(            """            UPDATE transactions            SET status = %s            WHERE transaction_id = %s            """,            ("SUCCESS", 1001),        )
```

The connection context commits on successful exit and rolls back on an exception, while closing the connection as its context ends.

For production applications, use appropriately configured connection pooling rather than creating and destroying a new database connection for every small operation.

## **49.4 Django and PostgreSQL**

Django provides a built-in PostgreSQL backend.

A simplified configuration:

```py
DATABASES = {    "default": {        "ENGINE": "django.db.backends.postgresql",        "NAME": "payment_platform",        "USER": "payment_api",        "PASSWORD": "...",        "HOST": "localhost",        "PORT": "5432",        "CONN_MAX_AGE": 60,        "OPTIONS": {            "sslmode": "verify-full",        },    }}
```

Real production credentials should come from protected configuration or a secret-management system.

### **49.5 Django ORM**

Example model:

```py
from django.db import modelsclass Merchant(models.Model):    merchant_code = models.CharField(        max_length=50,        unique=True,    )    merchant_name = models.CharField(        max_length=150,    )    active = models.BooleanField(        default=True,    )    created_at = models.DateTimeField(        auto_now_add=True,    )
```

Query:

```
merchants = Merchant.objects.filter(    active=True)
```

The ORM translates the operation into SQL.

Understand the generated SQL rather than assuming that ORM queries are always efficient.

### **49.6 Django transaction management**

```py
from django.db import transaction@transaction.atomicdef process_transaction(transaction_id):    payment = Payment.objects.select_for_update().get(        transaction_id=transaction_id    )    payment.status = "SUCCESS"    payment.save()
```

`transaction.atomic` establishes a transaction boundary.

`select_for_update()` uses PostgreSQL row-locking behavior within an appropriate transactional context.

Be deliberate about transaction length and external calls.

For example, avoid holding the database transaction open while waiting for an external acquirer response unless that behavior is deliberately required and its locking consequences are understood.

### **49.7 Django database pooling**

Current Django versions support connection pooling through Psycopg's pool integration.

This requires:

```
python -m pip install "psycopg[pool]"
```

A conceptual configuration:

```py
DATABASES = {    "default": {        "ENGINE": "django.db.backends.postgresql",        "NAME": "payment_platform",        "USER": "payment_api",        "HOST": "localhost",        "OPTIONS": {            "pool": True,        },        "CONN_MAX_AGE": 0,    }}
```

Django's current database documentation describes its Psycopg-backed pooling configuration and the relationship between pooling and `CONN_MAX_AGE`.

Use settings that match the actual Django version deployed.

## **49.8 SQLAlchemy**

SQLAlchemy is a popular Python SQL toolkit and ORM.

Main concepts:

- Engine.
- Connection.
- Connection pool.
- Session.
- ORM mapping.
- Core SQL expressions.
- Transactions.

Example:

```py
from sqlalchemy import create_engine, textengine = create_engine(    "postgresql+psycopg://payment_api:secret@localhost/payment_platform",    pool_size=10,    max_overflow=5,)with engine.connect() as connection:    result = connection.execute(        text(            """            SELECT transaction_id, amount            FROM transactions            WHERE merchant_id = :merchant_id            """        ),        {"merchant_id": 1001},    )    records = result.fetchall()    print(records)
```

For production, use a securely constructed DSN rather than embedding credentials in source code.

Documentation: [SQLAlchemy](https://docs.sqlalchemy.org/?utm_source=chatgpt.com).

## **49.9 Python and PostgreSQL best practices**

- Use parameterized queries.
- Use connection pools.
- Define transaction boundaries.
- Handle database errors.
- Avoid N+1 ORM queries.
- Use `select_related` and `prefetch_related` appropriately.
- Add indexes based on query patterns.
- Understand isolation levels.
- Manage migrations.
- Use explicit timestamps and timezone conventions.
- Measure ORM-generated SQL.
- Ensure retry logic does not duplicate business operations.

# **50. PostgreSQL integration with Rust**

Your Rust stack can interact with PostgreSQL using several database libraries.

## **50.1 Rust PostgreSQL ecosystem**

| Library        | Main characteristics                                             |
| -------------- | ---------------------------------------------------------------- |
| SQLx           | Async-capable SQL toolkit, compile-time query checking features. |
| Diesel         | ORM and query builder with strong typing.                        |
| SeaORM         | Async ORM.                                                       |
| tokio-postgres | Async PostgreSQL driver.                                         |
| postgres       | Synchronous PostgreSQL driver.                                   |

For a Tokio-based backend, SQLx and tokio-postgres are particularly relevant.

## **50.2 SQLx**

Async-capable SQL toolkit with support for PostgreSQL, SQLite, and MySQL, together with query and migration functionality.

[SQLx repository and documentation](https://github.com/launchbadge/sqlx?utm_source=chatgpt.com).

Install dependencies:

```toml
[dependencies]
tokio = {
    version = "1",
    features = ["macros", "rt-multi-thread"]
}

sqlx = {
    version = "0.8",
    features = [
        "runtime-tokio",
        "tls-rustls",
        "postgres",
        "derive",
        "macros",
        "migrate"
    ]
}
```

Choose a compatible released version and feature set when implementing the project.

## **50.3 Connection pool**

```rs
use sqlx::postgres::PgPoolOptions;

#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {

    let pool = PgPoolOptions::new()
        .max_connections(20)
        .connect(
            "postgres://payment_api:secret@localhost/payment_platform"
        )
        .await?;

    println!(
        "Connected: {}",
        pool.size()
    );

    Ok(())
}
```

A production connection should use appropriate TLS verification, secrets management, timeouts, and configuration rather than an embedded password string.

## **50.4 Query execution**

```rs
use sqlx::PgPool;

async fn get_transaction(
    pool: &PgPool,
    transaction_id: i64,
) -> Result<(), sqlx::Error> {

    let row = sqlx::query(
        """
        SELECT transaction_id, amount, status
        FROM transactions
        WHERE transaction_id = $1
        """
    )
    .bind(transaction_id)
    .fetch_optional(pool)
    .await?;

    println!("{row:?}");

    Ok(())
}
```

PostgreSQL parameters normally use `$1`, `$2`, and so on.

The exact Rust type must be compatible with the PostgreSQL column type.

## **50.5 Query macros**

SQLx provides macros such as:

- `query!`
- `query_as!`
- `query_scalar!`

Example:

```rs
let record = sqlx::query!(
    r#"
    SELECT transaction_id, amount
    FROM transactions
    WHERE transaction_id = $1
    "#,
    transaction_id
)
.fetch_optional(&pool)
.await?;
```

SQLx's compile-time query verification can validate SQL and column types against an appropriate database schema or offline metadata.

This is valuable, but it introduces build-time database or offline metadata requirements that need to be managed in CI.

## **50.6 Transactions in SQLx**

```rs
use sqlx::PgPool;

async fn update_transaction(
    pool: &PgPool,
    transaction_id: i64,
) -> Result<(), sqlx::Error> {

    let mut transaction = pool.begin().await?;

    sqlx::query(
        """
        UPDATE transactions
        SET status = $1
        WHERE transaction_id = $2
        """
    )
    .bind("SUCCESS")
    .bind(transaction_id)
    .execute(&mut *transaction)
    .await?;

    transaction.commit().await?;

    Ok(())
}
```

If the function exits with an error and the transaction is dropped before commit, SQLx rolls it back through its transaction management behavior.

In financial workflows, explicitly model business failures and ensure the correct rollback and reconciliation behavior.

## **50.7 Diesel**

Strongly typed SQL query builder and ORM ecosystem for Rust.

[Diesel documentation](https://diesel.rs/?utm_source=chatgpt.com).

Diesel is worth learning for:

- Typed schema definitions.
- Compile-time query construction.
- Relations.
- Associations.
- Migrations.
- Strongly typed domain/database integration.

## **50.8 SQLx versus Diesel**

| Consideration         | SQLx                              | Diesel                                                                                    |
| --------------------- | --------------------------------- | ----------------------------------------------------------------------------------------- |
| Primary abstraction   | SQL-oriented toolkit              | Typed query builder and ORM                                                               |
| Async                 | Yes                               | Core Diesel usage is generally synchronous; async integration requires additional tooling |
| Compile-time checking | Query macros with schema metadata | Strong compile-time query typing                                                          |
| Raw SQL               | Very natural                      | Supported                                                                                 |
| ORM abstraction       | Relatively lightweight            | More structured ORM facilities                                                            |
| Tokio integration     | Strong                            | Depends on chosen integration                                                             |
| Learning style        | SQL-first                         | Rust-type-system-oriented                                                                 |

Neither is automatically superior.

For your existing Tokio-oriented networking work, SQLx is a sensible starting point. Diesel is valuable for learning a more strongly modeled ORM and query-construction approach.

# **51. PostgreSQL application architecture for a payment platform**

Applied systems architecture

Now combine the database concepts into an architecture resembling the fintech platform you work with.

## **51.1 Logical application architecture**

**External systems**

POS terminals · Banks · Acquirers · Merchant applications

**API and Payment Gateway**

REST · Authentication · Authorization · Idempotency · Protocol handling

**Transaction services**

Validation · Routing · Authorization · Reversal · Settlement

**Merchant services**

Onboarding · Management · Terminal registration · Lifecycle

**Notification services**

MQTT · Events · Voice notification · Delivery tracking

**Security services**

Key-management integration · Audit · Identity · Access control

**Persistence and coordination**

Repositories · Database transactions · Idempotency · Outbox · Cache

**PostgreSQL**

System of record · Transactions · Audit metadata · Merchant data

**Redis**

Cache · Temporary state · Coordination · Rate limiting

## **51.2 Suggested database schemas**

A practical PostgreSQL logical organization:

```
payment_platform
│
├── identity
│   ├── users
│   ├── roles
│   ├── permissions
│   └── user_roles
│
├── merchant
│   ├── merchants
│   ├── merchant_contacts
│   ├── merchant_documents
│   └── merchant_accounts
│
├── terminal
│   ├── terminals
│   ├── terminal_configs
│   ├── terminal_keys_metadata
│   ├── terminal_events
│   └── terminal_subscriptions
│
├── payment
│   ├── transactions
│   ├── transaction_events
│   ├── transaction_attempts
│   ├── transaction_reversals
│   └── idempotency_records
│
├── routing
│   ├── acquirers
│   ├── routing_rules
│   └── routing_history
│
├── settlement
│   ├── settlements
│   ├── settlement_items
│   └── reconciliation_records
│
├── notification
│   ├── notification_events
│   ├── notification_outbox
│   └── notification_deliveries
│
├── audit
│   └── audit_events
│
└── reporting
    ├── transaction_summaries
    └── merchant_summaries
```

Not every schema must be implemented as a separate physical database. Separate schemas can organize objects while allowing appropriate relational transactions within one database.

## **51.3 Transaction table design**

Example:

```sql
CREATE TABLE payment.transactions (
    transaction_id UUID PRIMARY KEY,

    idempotency_key VARCHAR(150) NOT NULL UNIQUE,

    merchant_id BIGINT NOT NULL,

    terminal_id BIGINT NOT NULL,

    acquirer_id BIGINT,

    amount_minor_units BIGINT NOT NULL
        CHECK (amount_minor_units > 0),

    currency CHAR(3) NOT NULL,

    transaction_type VARCHAR(30) NOT NULL,

    status VARCHAR(30) NOT NULL,

    external_reference VARCHAR(150),

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_transaction_status
        CHECK (
            status IN (
                'PENDING',
                'AUTHORIZED',
                'SUCCESS',
                'FAILED',
                'REVERSED'
            )
        )
);
```

For a real multi-currency payment platform, validate the currency code, applicable scale, amount range, and transaction type against controlled domain rules.

The example deliberately does not include PAN, PIN, card verification codes, encryption keys, or other sensitive payment authentication data.

## **51.4 Idempotency**

Idempotency is the property that repeated requests with the same logical identity do not create duplicate business operations.

Consider:

```
Client sends payment request
       |
       v
Server processes request
       |
       v
Response is lost
       |
       v
Client retries request
```

Without idempotency, the system might create two transactions.

A unique idempotency key helps prevent this.

Example:

```sql
CREATE TABLE payment.idempotency_records (
    idempotency_key VARCHAR(150) PRIMARY KEY,

    request_hash BYTEA NOT NULL,

    transaction_id UUID,

    status VARCHAR(30) NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    expires_at TIMESTAMPTZ
);
```

A robust workflow should:

1. Receive an idempotency key.
2. Associate it with the authenticated client or merchant scope.
3. Compute a canonical request fingerprint.
4. Atomically reserve or insert the idempotency record.
5. Check whether a previous request already completed.
6. Reject reuse with a different request payload.
7. Return the previously recorded outcome where appropriate.
8. Handle concurrent requests using uniqueness and transactional coordination.
9. Define retention and expiry policies.

A unique constraint is the database-level foundation, but the complete behavior is an application-level protocol.

## **51.5 Transactional outbox pattern**

PostgreSQL transactions cannot automatically make a separate MQTT publication or an external HTTP call atomic.

The outbox pattern addresses this problem.

Instead of:

```
Update transaction
       |
       v
Publish MQTT
       |
       v
Commit database
```

Use:

```
BEGIN
   |
   +---- Update transaction status
   |
   +---- Insert outbox event
   |
COMMIT
   |
   v
Background publisher reads outbox
   |
   v
Publishes MQTT message
   |
   v
Marks event as delivered
```

The important property is that the transaction state and the intent to publish are committed together in PostgreSQL.

Example:

```sql
CREATE TABLE notification.outbox (
    event_id UUID PRIMARY KEY,

    aggregate_id UUID NOT NULL,

    event_type VARCHAR(100) NOT NULL,

    payload JSONB NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    published_at TIMESTAMPTZ
);
```

The application transaction:

```sql
BEGIN;

UPDATE payment.transactions
SET status = 'SUCCESS'
WHERE transaction_id = '00000000-0000-0000-0000-000000000001';

INSERT INTO notification.outbox (
    event_id,
    aggregate_id,
    event_type,
    payload
)
VALUES (
    gen_random_uuid(),
    '00000000-0000-0000-0000-000000000001',
    'payment.transaction.completed',
    '{"status":"SUCCESS"}'
);

COMMIT;
```

A background worker retrieves unpublished events, publishes them, and updates their delivery state.

### **Outbox worker locking**

Concurrent publishers can use:

```sql
SELECT *
FROM notification.outbox
WHERE published_at IS NULL
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 100;
```

For a production implementation, perform claiming in a short transaction, define lease/retry behavior where necessary, and carefully coordinate publication with acknowledgement handling.

An event may be published more than once when a worker crashes after publishing but before recording its delivery state.

Therefore, downstream consumers must be idempotent.

This is typically an at-least-once delivery design, not magically exactly-once delivery.

## **51.6 Data retention and partitioning**

For high-volume transaction history:

- Keep operational transaction data in a well-governed source-of-truth schema.
- Consider monthly range partitioning where workload and retention justify it.
- Keep security audit retention requirements separate from ordinary application cache retention.
- Archive only under a formally defined policy.
- Ensure settlement and reconciliation requirements are respected.
- Preserve records needed for investigations and disputes.

Do not implement automatic deletion of financial records without appropriate legal, regulatory, and business retention review.

# **52. PostgreSQL production architecture patterns**

## **52.1 Single-primary architecture**

```
Application Fleet
       |
       v
Connection Pooler
       |
       v
PostgreSQL Primary
```

Suitable for smaller deployments and early production stages where managed recovery and maintenance windows are acceptable.

## **52.2 Primary with standby**

```
Application
     |
     v
PgBouncer / Proxy
     |
     v
Primary
     |
     +---- WAL ----> Standby 1
     |
     +---- WAL ----> Standby 2
```

Suitable for recovery and, where appropriate, read scaling.

## **52.3 High-availability architecture**

```
               Applications
                     |
                     v
              Database Router
                     |
             +-------+-------+
             |               |
             v               v
         Primary          Standby
             |               ^
             |               |
             +---- WAL ------+
                     |
                     v
               WAL Archive
                     |
                     v
             Off-site Backups
```

This architecture requires additional components:

- Primary-role detection.
- Standby promotion.
- Network routing changes.
- Fencing or split-brain prevention.
- Backup verification.
- Recovery drills.

## **52.4 Disaster-recovery architecture**

A disaster-recovery design could maintain:

- A primary database in one location.
- A synchronous or asynchronous standby according to the RPO.
- Archived WAL outside the primary location.
- Independent encrypted backups.
- Restore procedures.
- Defined DNS or routing failover.
- Application and operational runbooks.

High availability and disaster recovery are related but distinct.

High availability handles service continuity through ordinary failures. Disaster recovery addresses larger incidents, including site loss, major data corruption, or loss of the entire primary environment.

# **53. PostgreSQL 19 — Version-specific developments to watch**

The PostgreSQL 19 RC 2 documentation describes several notable additions and changes.

These should be treated as PostgreSQL 19-specific until you verify the final GA build and release documentation.

| Feature                                        | Significance                                                        |
| ---------------------------------------------- | ------------------------------------------------------------------- |
| Native `REPACK` command                        | Reorganizes table storage and can reclaim space.                    |
| `REPACK (CONCURRENTLY)`                        | Repacking with reduced blocking of ordinary table reads and writes. |
| `pg_plan_advice`                               | Provides facilities for influencing query planning.                 |
| `pg_stash_advice`                              | Applies certain plan-advice mechanisms automatically.               |
| Parallel autovacuum improvements               | More parallel work during index maintenance.                        |
| Dynamic logical-replication enablement         | Changes the configuration workflow for logical replication.         |
| Logical replication of sequences               | Supports replication of sequence values.                            |
| Standby `WAIT` command                         | Adds facilities for read-your-writes synchronization.               |
| Query planner improvements                     | Changes in planning and execution behavior.                         |
| I/O worker improvements                        | More flexible I/O parallelism.                                      |
| Temporal-table documentation and functionality | Adds capabilities relevant to time-valid data modeling.             |

These developments are described in the PostgreSQL 19 release notes.

### **53.1 Why this matters**

For a production deployment, the existence of a feature in a release candidate does not automatically justify using it.

Evaluate:

- Final GA availability.
- Compatibility with extensions.
- Backup and restore procedures.
- ORM and driver compatibility.
- Upgrade requirements.
- Performance changes.
- Operational support.
- Security fixes.

For major-version upgrades, PostgreSQL supports approaches such as `pg_upgrade` and dump/restore. Logical replication can also be used as part of a carefully planned migration.

Read the version-specific migration notes before upgrading.

# **54. PostgreSQL modern best practices checklist**

This is the practical engineering checklist to retain when designing and operating PostgreSQL applications.

## **54.1 Database design**

- Use proper relational modeling.
- Define primary keys explicitly.
- Define foreign keys for relationships.
- Add appropriate unique and check constraints.
- Normalize operational data.
- Denormalize only for measured requirements.
- Use meaningful data types.
- Define timestamp and timezone conventions.
- Use integer minor units or an explicitly designed decimal model for financial amounts.
- Avoid unnecessary JSONB and array-based substitutes for relational data.

## **54.2 SQL development**

- Use parameterized queries.
- Avoid `SELECT *` in established application interfaces.
- Use transactions for logically related modifications.
- Avoid unnecessary `DISTINCT`.
- Understand join cardinality.
- Use `EXISTS` for existence checks.
- Use CTEs for query readability where appropriate.
- Understand window functions.
- Use keyset pagination for suitable large datasets.
- Validate SQL execution plans.

## **54.3 Transactions and concurrency**

- Understand MVCC.
- Understand transaction isolation.
- Keep transactions short.
- Avoid external network calls while holding database locks.
- Design consistent lock ordering.
- Handle deadlocks.
- Handle serialization failures.
- Implement application-level idempotency.
- Avoid long-running idle transactions.
- Use database constraints to protect important invariants.

## **54.4 Performance**

- Design indexes based on real workloads.
- Understand index maintenance cost.
- Monitor table and index growth.
- Run regular `ANALYZE` and maintain autovacuum.
- Inspect `EXPLAIN ANALYZE`.
- Monitor query statistics.
- Tune memory according to concurrency.
- Avoid unnecessarily large connection counts.
- Consider partitioning only when it solves a real problem.
- Benchmark representative workloads.

## **54.5 Reliability and operations**

- Configure WAL and durability appropriately.
- Maintain verified backups.
- Implement WAL archiving when PITR is required.
- Test actual recovery.
- Monitor replication lag.
- Define failover procedures.
- Prevent split brain.
- Monitor disk capacity.
- Configure appropriate timeouts.
- Document recovery objectives.
- Maintain versioned schema migrations.
- Plan upgrades and extension compatibility.

## **54.6 Security**

- Apply least privilege.
- Use SCRAM authentication.
- Enforce TLS for remote connections.
- Validate server certificates.
- Restrict network access.
- Protect credentials.
- Separate application and migration roles.
- Evaluate RLS for multi-tenant access.
- Review security-definer functions.
- Avoid unnecessary superuser use.
- Protect audit logs.
- Encrypt backups.
- Monitor authentication and privileged operations.

# **55. PostgreSQL quick technical reference**

## **55.1 Important SQL commands**

| Command                    | Purpose                                                       |
| -------------------------- | ------------------------------------------------------------- |
| `CREATE DATABASE`          | Create a database.                                            |
| `CREATE SCHEMA`            | Create a schema.                                              |
| `CREATE TABLE`             | Create a table.                                               |
| `ALTER TABLE`              | Modify a table.                                               |
| `DROP TABLE`               | Remove a table.                                               |
| `TRUNCATE`                 | Remove all table rows.                                        |
| `INSERT`                   | Insert records.                                               |
| `SELECT`                   | Query records.                                                |
| `UPDATE`                   | Modify records.                                               |
| `DELETE`                   | Delete records.                                               |
| `MERGE`                    | Perform conditional merge operations.                         |
| `CREATE INDEX`             | Create an index.                                              |
| `CREATE VIEW`              | Create a view.                                                |
| `CREATE MATERIALIZED VIEW` | Create a stored query result.                                 |
| `CREATE FUNCTION`          | Create a function.                                            |
| `CREATE PROCEDURE`         | Create a procedure.                                           |
| `GRANT`                    | Assign privileges.                                            |
| `REVOKE`                   | Remove privileges.                                            |
| `BEGIN`                    | Start transaction.                                            |
| `COMMIT`                   | Commit transaction.                                           |
| `ROLLBACK`                 | Roll back transaction.                                        |
| `SAVEPOINT`                | Create a transaction savepoint.                               |
| `EXPLAIN`                  | Display execution plan.                                       |
| `ANALYZE`                  | Collect planner statistics.                                   |
| `VACUUM`                   | Reclaim reusable storage and maintain visibility information. |
| `REINDEX`                  | Rebuild indexes.                                              |

## **55.2 Important PostgreSQL internal concepts**

| Concept          | Recall                                                             |
| ---------------- | ------------------------------------------------------------------ |
| Cluster          | Collection of databases managed by one PostgreSQL server instance. |
| Database         | Independent logical database within the cluster.                   |
| Schema           | Namespace for database objects.                                    |
| Heap             | Standard table storage structure.                                  |
| Page             | Fixed-sized storage unit.                                          |
| Tuple            | Stored row representation.                                         |
| `xmin`           | Insertion transaction metadata.                                    |
| `xmax`           | Deletion/superseding transaction metadata.                         |
| `ctid`           | Physical tuple location identifier.                                |
| TOAST            | Oversized attribute storage technique.                             |
| FSM              | Free Space Map.                                                    |
| Visibility Map   | Page visibility and freezing metadata.                             |
| WAL              | Write-Ahead Log.                                                   |
| LSN              | Log Sequence Number.                                               |
| Checkpoint       | Recovery checkpoint.                                               |
| MVCC             | Multi-Version Concurrency Control.                                 |
| VACUUM           | Old tuple cleanup and maintenance.                                 |
| HOT              | Heap-Only Tuple update optimization.                               |
| Autovacuum       | Automatic database maintenance.                                    |
| Buffer cache     | PostgreSQL shared buffers and OS page cache.                       |
| Query planner    | Selects execution plans.                                           |
| Executor         | Runs query plans.                                                  |
| Replication slot | Retains WAL or decoded changes for a consumer.                     |

## **55.3 Important data types**

| Type               | Typical application                  |
| ------------------ | ------------------------------------ |
| `SMALLINT`         | Small counters.                      |
| `INTEGER`          | Standard integer.                    |
| `BIGINT`           | Large identifiers and counters.      |
| `NUMERIC`          | Exact decimal arithmetic.            |
| `REAL`             | Approximate single precision.        |
| `DOUBLE PRECISION` | Approximate double precision.        |
| `BOOLEAN`          | True/false.                          |
| `TEXT`             | Text.                                |
| `VARCHAR(n)`       | Bounded text.                        |
| `BYTEA`            | Binary data.                         |
| `DATE`             | Calendar date.                       |
| `TIMESTAMP`        | Timestamp without timezone.          |
| `TIMESTAMPTZ`      | Timezone-aware instant semantics.    |
| `UUID`             | Universally unique identifier.       |
| `JSON`             | JSON text representation.            |
| `JSONB`            | Binary-oriented JSON representation. |
| `ARRAY`            | Array data.                          |
| `ENUM`             | Named finite values.                 |
| `RANGE`            | Interval representation.             |
| `INET`             | Network address.                     |
| `MACADDR`          | MAC address.                         |

## **55.4 Index types**

| Type    | Primary use                         |
| ------- | ----------------------------------- |
| B-tree  | Equality, range, ordering.          |
| Hash    | Equality.                           |
| GIN     | JSONB, arrays, full-text search.    |
| GiST    | Spatial and range operations.       |
| SP-GiST | Partitioned search structures.      |
| BRIN    | Large physically correlated tables. |

## **55.5 Important system views**

| View                   | Use                          |
| ---------------------- | ---------------------------- |
| `pg_stat_activity`     | Active sessions.             |
| `pg_locks`             | Lock monitoring.             |
| `pg_stat_database`     | Database statistics.         |
| `pg_stat_user_tables`  | Table statistics.            |
| `pg_stat_user_indexes` | Index usage.                 |
| `pg_stat_replication`  | Replication senders.         |
| `pg_stat_wal`          | WAL statistics.              |
| `pg_replication_slots` | Replication slot monitoring. |
| `pg_stat_archiver`     | WAL archive monitoring.      |
| `pg_stat_statements`   | Query performance.           |
| `pg_settings`          | Configuration settings.      |
| `pg_roles`             | Role metadata.               |
| `pg_indexes`           | Index definitions.           |
| `pg_tables`            | Table metadata.              |
| `pg_class`             | Relation metadata.           |
| `pg_constraint`        | Constraint metadata.         |

## **55.6 Essential command-line tools**

| Tool              | Purpose                                      |
| ----------------- | -------------------------------------------- |
| `psql`            | Interactive SQL client.                      |
| `pg_dump`         | Single-database logical backup.              |
| `pg_dumpall`      | Cluster-level logical dump.                  |
| `pg_restore`      | Restore archive-format dumps.                |
| `pg_basebackup`   | Physical base backup.                        |
| `pg_verifybackup` | Verify a supported physical backup manifest. |
| `pg_ctl`          | Server control.                              |
| `pg_config`       | Installation and build information.          |
| `pg_isready`      | Connection readiness check.                  |
| `pg_upgrade`      | Major-version upgrade.                       |
| `vacuumdb`        | Vacuum databases.                            |
| `reindexdb`       | Rebuild indexes.                             |
| `createdb`        | Create database.                             |
| `dropdb`          | Delete database.                             |
| `createuser`      | Create role with login.                      |
| `dropuser`        | Remove role.                                 |

## **55.7 Useful**`psql`**commands**

```
\l              List databases
\c database     Connect to database
\dn             List schemas
\dt             List tables
\d table_name   Describe table
\di             List indexes
\dv             List views
\df             List functions
\du             List roles
\dx             List extensions
\dp             List access privileges
\conninfo       Connection information
\timing         Show query execution time
\i file.sql     Execute SQL file
\o output.txt   Redirect query output
\q              Quit
```

## **55.8 Common PostgreSQL errors**

| SQLSTATE | Meaning                       |
| -------- | ----------------------------- |
| `23502`  | Not-null violation.           |
| `23503`  | Foreign-key violation.        |
| `23505`  | Unique violation.             |
| `23514`  | Check violation.              |
| `22001`  | String data right truncation. |
| `22003`  | Numeric value out of range.   |
| `22P02`  | Invalid text representation.  |
| `40001`  | Serialization failure.        |
| `40P01`  | Deadlock detected.            |
| `42501`  | Insufficient privilege.       |
| `42601`  | Syntax error.                 |
| `42P01`  | Undefined table.              |
| `42703`  | Undefined column.             |
| `53300`  | Too many connections.         |
| `57014`  | Query cancelled.              |

These SQLSTATE codes are useful for application-level error classification and incident investigation.

# **56. PostgreSQL knowledge assessment**

Use these questions to assess your understanding.

### **Database theory and design**

1. Explain the relational model.
2. What is a candidate key?
3. Explain a composite primary key.
4. Describe referential integrity.
5. What are functional dependencies?
6. Explain 1NF, 2NF, and 3NF.
7. What is BCNF?
8. Explain denormalization.
9. Compare surrogate and natural keys.
10. Describe one-to-one, one-to-many, and many-to-many relationships.

### **SQL**

11. Compare `UNION` and `UNION ALL`.
12. Explain `INNER JOIN` and `LEFT JOIN`.
13. What is a correlated subquery?
14. Explain CTEs.
15. Explain recursive CTEs.
16. Compare `WHERE` and `HAVING`.
17. Explain aggregate functions and window functions.
18. What does `LATERAL` do?
19. Explain NULL and three-valued logic.
20. Explain UPSERT and `ON CONFLICT`.

### **PostgreSQL internals**

21. Explain PostgreSQL client-server architecture.
22. What is a backend process?
23. What are shared buffers?
24. Explain page layout.
25. What is a heap tuple?
26. Explain `xmin`, `xmax`, and `ctid`.
27. What is TOAST?
28. Explain WAL and LSN.
29. Why are checkpoints necessary?
30. Explain crash recovery.

### **Transactions and concurrency**

31. Explain ACID.
32. What is MVCC?
33. Why do dead tuples occur?
34. Explain autovacuum.
35. Compare Read Committed and Repeatable Read.
36. What is Serializable Snapshot Isolation?
37. Explain row-level and table-level locks.
38. What is deadlock?
39. Explain `FOR UPDATE`.
40. When should `SKIP LOCKED` be used?

### **Performance and reliability**

41. Explain B-tree, GIN, GiST, and BRIN.
42. What is selectivity?
43. What is cardinality estimation?
44. Explain sequential and index scans.
45. What is an index-only scan?
46. Explain `EXPLAIN ANALYZE`.
47. What is partition pruning?
48. Explain HOT updates.
49. What is connection pooling?
50. Why is `work_mem` not a global per-server limit?

### **Administration and security**

51. Explain role inheritance and least privilege.
52. What is `pg_hba.conf`?
53. Explain SCRAM authentication.
54. How does TLS certificate verification work?
55. What is row-level security?
56. What is a security-definer function?
57. Explain physical versus logical replication.
58. What is a replication slot?
59. Explain PITR.
60. Compare RPO and RTO.

### **Application integration**

61. Explain the ORM and database-driver distinction.
62. How does Django manage database transactions?
63. Why use parameterized queries?
64. How does SQLx connection pooling work?
65. What is compile-time query checking?
66. Explain database migrations.
67. What is the expand-and-contract strategy?
68. Explain transactional outbox architecture.
69. Why is outbox delivery generally at least once?
70. How would you design a resilient payment transaction database?

# **57. Recommended PostgreSQL technical reading**

These should become part of your permanent database knowledge base.

**1. PostgreSQL Official Documentation**

Primary reference

The authoritative reference for SQL, administration, architecture, configuration, and internals.

[PostgreSQL 18 documentation](https://www.postgresql.org/docs/18/?utm_source=chatgpt.com).

**2. PostgreSQL Internals**

Study physical storage, pages, tuple layouts, TOAST, indexes, and WAL.

[Database physical storage](https://www.postgresql.org/docs/18/storage.html?utm_source=chatgpt.com).

**3. Concurrency Control**

MVCC, transaction isolation, locks, and concurrent transaction behavior.

[Concurrency control](https://www.postgresql.org/docs/18/mvcc.html?utm_source=chatgpt.com).

**4. Query Optimization**

Execution plans, optimizer behavior, indexing, and performance analysis.

[Performance tips](https://www.postgresql.org/docs/18/performance-tips.html?utm_source=chatgpt.com).

**5. Backup and Recovery**

Logical backups, physical backups, WAL archiving, PITR, and recovery procedures.

[Backup and Restore](https://www.postgresql.org/docs/18/backup.html?utm_source=chatgpt.com).

**6. High Availability**

Streaming replication, synchronous replication, standby servers, and failover.

[High Availability and Replication](https://www.postgresql.org/docs/18/high-availability.html?utm_source=chatgpt.com).

**7. Security**

Authentication, roles, database privileges, and row-level security.

[Client authentication](https://www.postgresql.org/docs/18/client-authentication.html?utm_source=chatgpt.com) · [Role management](https://www.postgresql.org/docs/18/user-manag.html?utm_source=chatgpt.com).

**8. PostgreSQL Wiki**

Additional technical discussions, community material, and development information.

[PostgreSQL Wiki](https://wiki.postgresql.org/?utm_source=chatgpt.com).

**9. SQL Standard**

Learn the SQL language and the relationship between SQL standard behavior and PostgreSQL-specific extensions.

[ISO/IEC 9075 SQL standard catalogue](https://www.iso.org/standard/76583.html?utm_source=chatgpt.com).

# **58. Final conceptual summary**

**What you should take away from PostgreSQL**

PostgreSQL is a transactional relational database engine with a sophisticated storage system, MVCC concurrency control, query planner, indexing infrastructure, WAL-based crash recovery, and extensible SQL architecture.

**What you should understand internally**

Know how records are stored in pages, how tuple versions work, why vacuum is necessary, how WAL protects durability, how transactions interact, and how PostgreSQL chooses query execution plans.

**What you should be able to build**

Relational schemas, financial transaction storage, reporting systems, multi-tenant applications, transactional APIs, data pipelines, and highly available database deployments.

**The most valuable engineering skill**

Being able to reason about data integrity, concurrent changes, query execution costs, transaction failure, and recoverability—not simply writing SQL queries.

**The central principle**

PostgreSQL should be treated as a critical system-of-record component whose correctness, security, durability, availability, and operational recovery are designed together.
