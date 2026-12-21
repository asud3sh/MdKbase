# 14 · DATABASES

## 14.1 Database Foundations

### DBMS Basics

**Definition:** A Database Management System (DBMS) is software that provides mechanisms for defining, storing, querying, updating, securing, and recovering structured or unstructured data.

A DBMS manages the data independently of the applications that use it.

**Core responsibilities:**

- Data definition and schema management
- Data insertion, retrieval, and modification
- Query processing and optimization
- Transaction management
- Concurrency control
- Storage and indexing
- Backup and recovery
- Authentication and authorization
- Integrity constraint enforcement
- Monitoring and administration

**Database terminology:**

| Term               | Meaning                                   |
| ------------------ | ----------------------------------------- |
| Database           | Organized collection of data              |
| DBMS               | Software managing databases               |
| Database instance  | Data stored at a particular point in time |
| Schema             | Logical definition and structure of data  |
| Table              | Relation represented as rows and columns  |
| Row / tuple        | Individual record                         |
| Column / attribute | Named property                            |
| Constraint         | Rule restricting valid data               |
| View               | Virtual or materialized query result      |
| Transaction        | Logical unit of database work             |

**Types of DBMS:**

| Type            | Data model                       | Examples              |
| --------------- | -------------------------------- | --------------------- |
| Relational      | Tables and relations             | PostgreSQL, MySQL     |
| Key-value       | Key → value                      | Redis, DynamoDB       |
| Document        | JSON-like documents              | MongoDB, CouchDB      |
| Wide-column     | Column families                  | Cassandra, HBase      |
| Graph           | Nodes and relationships          | Neo4j, JanusGraph     |
| Time-series     | Timestamped measurements         | InfluxDB, TimescaleDB |
| Vector          | Embeddings and similarity search | Milvus, Weaviate      |
| Object          | Objects and metadata             | MinIO, Amazon S3      |
| Distributed SQL | Distributed relational model     | CockroachDB, TiDB     |

**Core DBMS architecture:**

```
             Application / Client
                      |
                      v
                SQL / Query API
                      |
                      v
             +------------------+
             |   Query Parser    |
             +------------------+
                      |
                      v
             +------------------+
             | Query Optimizer  |
             +------------------+
                      |
                      v
             +------------------+
             | Query Executor   |
             +------------------+
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Buffer       Transaction  Storage
        Pool         Manager      Engine
          |           |           |
          +-----------+-----------+
                      |
                      v
               Persistent Storage
```

**Recall:** *A DBMS manages data, transactions, access, and recovery.*

### Database Architecture

**Three-schema architecture:**

1. **External level:** User-specific views of data.
2. **Conceptual level:** Overall logical database structure.
3. **Internal level:** Physical storage organization.

```
          External Level
        /       |       \
     View A   View B   View C
        \       |       /
         Conceptual Schema
                 |
          Internal Schema
                 |
          Physical Storage
```

**Data independence:**

- **Logical data independence:** Change the conceptual schema without requiring changes to external views or applications.
- **Physical data independence:** Change physical storage without changing the logical schema.

Examples:

- Adding an index should not require rewriting application queries.
- Changing a table's physical organization should not alter its logical meaning.

### Database Deployment Models

| Model               | Description                                                             |
| ------------------- | ----------------------------------------------------------------------- |
| Embedded database   | Database runs inside or alongside an application                        |
| Client-server       | Applications connect to a database server                               |
| Centralized         | Database managed from a central system                                  |
| Distributed         | Data distributed across multiple nodes                                  |
| Cloud-managed       | Provider manages infrastructure and operations                          |
| Serverless database | Capacity is provisioned or scaled through a managed service abstraction |
| In-memory           | Primary working data resides in memory                                  |
| Edge database       | Data stored and processed close to devices                              |

**Recall:** *Logical structure and physical storage are separate concerns.*

---

## 14.2 Relational Database Theory

### Relational Model

**Definition:** The relational model represents data as relations. A relation is mathematically a set of tuples, with attributes defining the properties of each tuple.

In practical SQL databases:

- A relation is represented by a table.
- A tuple is represented by a row.
- An attribute is represented by a column.

**Example:**

**Customer**

| customer_id | name | email                                       |
| ----------- | ---- | ------------------------------------------- |
| 101         | Anil | [anil@example.com](mailto:anil@example.com) |
| 102         | Maya | [maya@example.com](mailto:maya@example.com) |
| 103         | Ravi | [ravi@example.com](mailto:ravi@example.com) |

**Properties of the mathematical relational model:**

- Relations are sets of tuples.
- Duplicate tuples are not part of the pure relational model.
- Tuple ordering is irrelevant.
- Attribute ordering is conceptually irrelevant.
- Attributes have defined domains.

**SQL distinction:** SQL tables commonly use bag (multiset) semantics, meaning duplicates can exist unless prevented by constraints or removed with `DISTINCT`.

### Keys

**Primary key:** Attribute or set of attributes uniquely identifying a row.

**Candidate key:** Minimal set of attributes capable of uniquely identifying a row.

**Alternate key:** Candidate key not selected as the primary key.

**Foreign key:** Attribute or set of attributes referencing a candidate key, usually a primary key, in another table.

**Composite key:** Key containing multiple attributes.

**Superkey:** Any attribute set that uniquely identifies a row, possibly containing unnecessary attributes.

**Surrogate key:** Artificial identifier created for database identity.

**Natural key:** Identifier derived from real-world data.

**Example:**

```
CUSTOMER
---------
customer_id PK
email UNIQUE
name

ORDER
---------
order_id PK
customer_id FK
order_date
```

**Key selection considerations:**

- Stability
- Uniqueness
- Size
- Meaning
- Privacy
- Index performance
- Compatibility with external systems

### Integrity Constraints

Constraints enforce valid database states.

| Constraint  | Purpose                                                                |
| ----------- | ---------------------------------------------------------------------- |
| PRIMARY KEY | Unique, non-null row identifier                                        |
| FOREIGN KEY | Referential integrity                                                  |
| UNIQUE      | Prevent duplicate values                                               |
| NOT NULL    | Require a value                                                        |
| CHECK       | Enforce a Boolean condition                                            |
| DEFAULT     | Supply a default value                                                 |
| EXCLUSION   | Prevent conflicting values under defined operators in supporting DBMSs |

**Referential integrity actions:**

- `RESTRICT`
- `NO ACTION`
- `CASCADE`
- `SET NULL`
- `SET DEFAULT`

**Example:** A foreign key from `orders.customer_id` to `customers.customer_id` prevents an order from referencing a nonexistent customer, subject to the constraint's configured behavior.

### Codd's Rules

E. F. Codd proposed rules describing the characteristics of a relational DBMS.

The commonly referenced set consists of Rule 0 and Rules 1–12.

Key ideas include:

- Information represented through tables
- Guaranteed access through table, key, and column
- Systematic treatment of NULL values
- Relational catalog
- Comprehensive relational language
- View updating
- Set-level insert, update, and delete
- Physical data independence
- Logical data independence
- Integrity independence
- Distribution independence
- Non-subversion of integrity constraints

**Important:** Codd's rules are a conceptual standard for relational systems, not a checklist that every SQL product fully implements.

**Recall:** *Keys identify records; constraints protect relationships.*

### Relational Algebra

**Definition:** Relational algebra is a formal query language that operates on relations and produces relations.

It forms a theoretical foundation for relational query processing.

| Symbol    | Operation         | Meaning                                |
| --------- | ----------------- | -------------------------------------- |
| (\sigma)  | Selection         | Filter rows                            |
| (\pi)     | Projection        | Select attributes                      |
| (\rho)    | Rename            | Rename relations or attributes         |
| (\cup)    | Union             | Combine compatible relations           |
| (\cap)    | Intersection      | Common tuples                          |
| (-)       | Difference        | Tuples in one relation but not another |
| (\times)  | Cartesian product | All tuple pairs                        |
| (\bowtie) | Join              | Combine tuples based on a condition    |
| (\div)    | Division          | Express certain "for all" queries      |

**Selection:**

[\
\sigma\_{age>18}(Customer)\
]

Returns customers whose age is greater than 18.

**Projection:**

[\
\pi\_{name,email}(Customer)\
]

Returns only the name and email attributes.

**Join:**

[\
Customer\bowtie\_{Customer.id=Order.customer_id}Order\
]

Combines customers with their orders.

**Relational algebra properties:**

- Selection can often be pushed closer to source relations.
- Projection can reduce intermediate data.
- Some joins can be reordered.
- Union and intersection require compatible relations.
- Relational operations can be composed.

### Relational Calculus

Relational calculus is a declarative formalism describing what data is required rather than how to retrieve it.

**Two forms:**

- Tuple relational calculus
- Domain relational calculus

**Difference:**

| Relational algebra                      | Relational calculus                        |
| --------------------------------------- | ------------------------------------------ |
| Operational / procedural expression     | Declarative expression                     |
| Specifies relational operations         | Specifies logical conditions               |
| Describes how relations are transformed | Describes which tuples satisfy a predicate |

SQL is declarative and is influenced by relational calculus and relational algebra.

**Recall:** *Algebra describes operations; calculus describes conditions.*

---

## 14.3 SQL and Database Programming

### SQL Fundamentals

**SQL (Structured Query Language):** Declarative language used to define, query, manipulate, and control relational databases.

**SQL command categories:**

| Category | Purpose                    | Commands                      |
| -------- | -------------------------- | ----------------------------- |
| DDL      | Define database structures | CREATE, ALTER, DROP, TRUNCATE |
| DML      | Modify data                | INSERT, UPDATE, DELETE, MERGE |
| DQL      | Retrieve data              | SELECT                        |
| DCL      | Control permissions        | GRANT, REVOKE                 |
| TCL      | Manage transactions        | COMMIT, ROLLBACK, SAVEPOINT   |

**Basic query structure:**

```
SELECT columns
FROM table
WHERE condition
GROUP BY columns
HAVING aggregate_condition
ORDER BY columns
LIMIT number;
```

**Logical query processing order:**

```
FROM / JOIN
     |
     v
WHERE
     |
     v
GROUP BY
     |
     v
HAVING
     |
     v
SELECT
     |
     v
DISTINCT
     |
     v
ORDER BY
     |
     v
LIMIT / OFFSET
```

This is a conceptual processing order; physical execution may be reorganized by the optimizer.

### SQL Data Types

**Numeric:**

- SMALLINT
- INTEGER
- BIGINT
- NUMERIC / DECIMAL
- REAL
- DOUBLE PRECISION

**Character:**

- CHAR
- VARCHAR
- TEXT

**Temporal:**

- DATE
- TIME
- TIMESTAMP
- TIMESTAMPTZ
- INTERVAL

**Other common types:**

- BOOLEAN
- UUID
- JSON / JSONB
- BYTEA / BLOB
- ENUM
- ARRAY
- Spatial types

**Precision consideration:** Use exact decimal types for financial amounts when appropriate. Binary floating-point types can introduce rounding representation errors.

### SQL Joins

| Join            | Result                                                                    |
| --------------- | ------------------------------------------------------------------------- |
| INNER JOIN      | Matching rows from both relations                                         |
| LEFT JOIN       | All left rows and matching right rows                                     |
| RIGHT JOIN      | All right rows and matching left rows                                     |
| FULL OUTER JOIN | All rows from both sides, matched where possible                          |
| CROSS JOIN      | Cartesian product                                                         |
| SELF JOIN       | Relation joined to itself                                                 |
| LATERAL JOIN    | Allows a subquery to reference preceding FROM items in supporting systems |

**INNER JOIN:**

```
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o
    ON c.customer_id = o.customer_id;
```

**LEFT JOIN:**

```
SELECT c.name, o.order_id
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;
```

**Important:** A condition placed in `WHERE` can remove unmatched rows from an outer join and effectively change its behavior. Understand the difference between join predicates and post-join filtering.

### Aggregation

Common aggregate functions:

- COUNT
- SUM
- AVG
- MIN
- MAX
- STRING_AGG or equivalent
- ARRAY_AGG or equivalent

**GROUP BY:** Groups rows sharing selected values.

**HAVING:** Filters groups after aggregation.

**NULL behavior:** Most aggregate functions ignore NULL values. `COUNT(*)` counts rows; `COUNT(column)` counts non-NULL values.

### Subqueries and CTEs

**Subquery:** Query nested inside another query.

**Common forms:**

- Scalar subquery
- Row subquery
- Table subquery
- Correlated subquery
- EXISTS / NOT EXISTS

**CTE (Common Table Expression):**

```
WITH customer_orders AS (
    SELECT customer_id, COUNT(*) AS order_count
    FROM orders
    GROUP BY customer_id
)
SELECT *
FROM customer_orders
WHERE order_count > 5;
```

**Recursive CTE:** Useful for hierarchical and graph-like traversal.

### Window Functions

Window functions calculate values across a set of related rows without collapsing them into one grouped row.

**Common functions:**

| Function    | Purpose                    |
| ----------- | -------------------------- |
| ROW_NUMBER  | Sequential row numbering   |
| RANK        | Ranking with gaps for ties |
| DENSE_RANK  | Ranking without gaps       |
| LAG         | Access a preceding row     |
| LEAD        | Access a following row     |
| FIRST_VALUE | First value in a window    |
| LAST_VALUE  | Last value in a window     |
| NTILE       | Divide rows into buckets   |
| SUM OVER    | Running or windowed sum    |
| AVG OVER    | Windowed average           |

**Example:**

```
SELECT
    customer_id,
    order_date,
    amount,
    ROW_NUMBER() OVER (
        PARTITION BY customer_id
        ORDER BY order_date DESC
    ) AS order_rank
FROM orders;
```

**Window components:**

- Partition
- Ordering
- Frame

**Frame types:**

- ROWS
- RANGE
- GROUPS (where supported)

**Recall:** *GROUP BY collapses rows; window functions preserve rows.*

### SQL NULL Semantics

NULL represents missing, unknown, or inapplicable information, depending on the schema's semantics.

SQL uses three-valued logic:

- TRUE
- FALSE
- UNKNOWN

**Examples:**

- `NULL = NULL` is UNKNOWN.
- `NULL <> 10` is UNKNOWN.
- `IS NULL` tests for NULL.
- `COALESCE()` returns the first non-NULL value.
- `NULLIF(a,b)` returns NULL when the values are equal.

**Important:** NULL is not equivalent to zero, an empty string, or a normal value.

### Views and Materialized Views

**View:** A named query exposed as a virtual table.

**Materialized view:** Stores a query result physically and requires refresh or maintenance.

| View                                                                 | Materialized view                       |
| -------------------------------------------------------------------- | --------------------------------------- |
| Usually computes from underlying data when queried                   | Stores computed results                 |
| Avoids duplicate storage of result                                   | Requires storage                        |
| Reflects current underlying data according to transaction visibility | May become stale until refreshed        |
| Useful for abstraction and security                                  | Useful for expensive analytical queries |

### Stored Procedures, Functions, and Triggers

**Stored procedure:** Database-side routine that performs operations.

**Function:** Routine that returns a value or table, depending on the DBMS.

**Trigger:** Automatically executes in response to defined database events.

**Uses:**

- Enforce business rules
- Audit changes
- Automate database operations
- Maintain derived information

**Risks:**

- Hidden side effects
- Harder debugging
- Vendor-specific behavior
- Unexpected transaction coupling

**Recall:** *SQL expresses data intent; the DBMS chooses execution.*

---

## 14.4 Database Design and Normalization

### Database Design Process

A typical database design process:

1. Requirements analysis
2. Identify entities and relationships
3. Define attributes
4. Identify keys
5. Create conceptual model
6. Create logical schema
7. Normalize relations
8. Choose physical data types and indexes
9. Define constraints
10. Validate with application queries
11. Review performance and security

### Entity-Relationship Modeling

**Entity:** A distinguishable object or concept.

**Attribute:** A property of an entity.

**Relationship:** Association between entities.

**Cardinality:**

- One-to-one
- One-to-many
- Many-to-many

**Example:**

```
CUSTOMER
   |
   | 1
   |
   | N
  ORDER
   |
   | N
   |
   | 1
PRODUCT
```

A many-to-many relationship between orders and products is usually represented using an associative entity such as `order_items`.

```
CUSTOMER 1 ---- N ORDER
                    |
                    |
                    1
                    |
                    N
               ORDER_ITEM
                    |
                    N
                    |
                    1
                 PRODUCT
```

### ER Diagram Notation

Common notations:

- Chen notation
- Crow's Foot notation
- UML class-style diagrams

**Crow's Foot symbols:**

- Circle: Optional
- Bar: One
- Crow's foot: Many

### Functional Dependencies

A functional dependency describes how one attribute set determines another.

[\
X\rightarrow Y\
]

Means each value of X determines exactly one value of Y within the relation.

**Example:**

[\
customer_id\rightarrow customer_name\
]

A customer ID determines the associated customer name.

**Types:**

- Full functional dependency
- Partial dependency
- Transitive dependency
- Trivial dependency
- Non-trivial dependency

Functional dependencies are the theoretical basis for normalization.

### Normalization

**Goal:** Reduce redundancy and prevent update anomalies.

**Database anomalies:**

| Anomaly   | Explanation                                           |
| --------- | ----------------------------------------------------- |
| Insertion | Cannot insert one fact without another unrelated fact |
| Update    | Same fact must be changed in multiple places          |
| Deletion  | Deleting one record accidentally removes another fact |

**Normal forms:**

| Normal form | Main requirement                                                                     |
| ----------- | ------------------------------------------------------------------------------------ |
| 1NF         | Atomic attribute values under the chosen relational model                            |
| 2NF         | 1NF and no partial dependency of non-prime attributes on candidate keys              |
| 3NF         | 2NF and no inappropriate transitive dependency; formal determinant condition applies |
| BCNF        | Every non-trivial determinant is a superkey                                          |
| 4NF         | BCNF and no non-trivial multivalued dependency unless determinant is a superkey      |
| 5NF         | Non-trivial join dependencies are implied by candidate keys                          |

**1NF — First Normal Form**

- No repeating groups.
- Values are atomic relative to the chosen domain.
- Each row can be uniquely identified.

**2NF — Second Normal Form**

- Must satisfy 1NF.
- No non-prime attribute depends on only part of a candidate key.

Most relevant when composite candidate keys exist.

**3NF — Third Normal Form**

- Must satisfy 2NF.
- Removes problematic transitive dependencies.

Formal condition: For every non-trivial functional dependency (X\rightarrow A), either X is a superkey or A is a prime attribute.

**BCNF — Boyce-Codd Normal Form**

For every non-trivial functional dependency:

[\
X\rightarrow Y\
]

X must be a superkey.

BCNF is stricter than 3NF.

**4NF — Fourth Normal Form**

Removes problematic multivalued dependencies.

**5NF — Fifth Normal Form**

Addresses join dependencies that cannot be reduced further without loss of information.

### Normalization Example

Suppose a table contains:

```
ORDER
------------------------------------------------
order_id | customer_id | customer_name | product
```

The customer's name is repeated for every order.

A normalized design separates the entities:

```
CUSTOMER
-----------------------------
customer_id | customer_name

ORDER
-----------------------------
order_id | customer_id

ORDER_ITEM
-----------------------------
order_id | product_id | quantity
```

Benefits:

- Customer information stored once.
- Fewer update anomalies.
- Better referential integrity.
- Clearer entity ownership.

### Denormalization

**Definition:** Deliberately introducing redundancy or precomputed data to improve query performance or simplify reads.

Techniques:

- Duplicate selected attributes
- Precomputed aggregates
- Materialized views
- Cached query results
- Read-optimized tables

**Trade-offs:**

- Faster reads
- More complex writes
- Increased storage
- Synchronization requirements
- Potentially stale data

**Recall:** *Normalize for correctness; denormalize deliberately for workload performance.*

---

## 14.5 Transactions and ACID

### ACID Properties

**Atomicity:** All operations in a transaction succeed or none take effect.

**Consistency:** A transaction preserves defined database invariants.

**Isolation:** Concurrent transactions behave according to the selected isolation model.

**Durability:** Committed changes survive failures according to the database's durability guarantees.

**Transaction example:**

```
BEGIN
   |
   v
Debit Account A
   |
   v
Credit Account B
   |
   v
COMMIT
```

If an operation fails before commit:

```
BEGIN
   |
   v
Debit Account A
   |
   v
Credit Account B
   |
  Error
   |
   v
ROLLBACK
```

### Transaction Lifecycle

```
       Begin
          |
          v
       Active
          |
      +---+---+
      |       |
   Commit   Failure
      |       |
      v       v
  Committed Aborted
      |       |
      v       v
   Complete Restart
```

### Isolation Levels

Isolation controls the visibility and effects of concurrent transactions.

**Common anomalies:**

| Anomaly             | Description                                                                         |
| ------------------- | ----------------------------------------------------------------------------------- |
| Dirty read          | Read uncommitted data from another transaction                                      |
| Non-repeatable read | Re-reading a row returns a different committed value                                |
| Phantom read        | Repeating a predicate query returns a different set of rows                         |
| Lost update         | Concurrent updates overwrite one another                                            |
| Write skew          | Concurrent transactions preserve individual checks but jointly violate an invariant |

**Common SQL isolation levels:**

| Isolation level  | Dirty read | Non-repeatable read | Phantom read                               |
| ---------------- | ---------- | ------------------- | ------------------------------------------ |
| Read uncommitted | Possible   | Possible            | Possible                                   |
| Read committed   | Prevented  | Possible            | Possible                                   |
| Repeatable read  | Prevented  | Prevented           | Standard permits, implementation-dependent |
| Serializable     | Prevented  | Prevented           | Prevented                                  |

**Important:** Actual behavior depends on the DBMS implementation. Snapshot isolation, for example, is not identical to serializable isolation.

### Snapshot Isolation

Under snapshot isolation, a transaction reads from a consistent snapshot of committed data.

**Advantages:**

- Readers generally do not block writers.
- Consistent read view.
- Reduced read contention.

**Limitation:** Write skew can occur when concurrent transactions update different rows based on overlapping predicates.

### Serializable Isolation

The strongest commonly defined SQL isolation level.

Its goal is to make concurrent execution equivalent to some serial ordering of transactions.

**Implementation strategies:**

- Strict two-phase locking
- Serializable snapshot isolation
- Predicate locking or range locking
- Conflict detection and transaction abort

### Concurrency Control

**Two-Phase Locking (2PL):**

1. Growing phase: acquire locks.
2. Shrinking phase: release locks; no new locks can be acquired.

```
Growing Phase
   Acquire Locks
        |
        v
   Lock Point
        |
        v
Shrinking Phase
   Release Locks
```

**Strict 2PL:** Holds exclusive locks until commit or abort, simplifying recovery and preventing certain cascading effects.

**Lock types:**

| Lock                             | Purpose                                                        |
| -------------------------------- | -------------------------------------------------------------- |
| Shared (S)                       | Read access                                                    |
| Exclusive (X)                    | Write access                                                   |
| Intention shared (IS)            | Indicates planned shared locks at lower levels                 |
| Intention exclusive (IX)         | Indicates planned exclusive locks at lower levels              |
| Shared intention exclusive (SIX) | Shared access at one level with planned exclusive access below |

**Lock granularity:**

- Database
- Table
- Page
- Row
- Key range

**Trade-off:** Fine-grained locks improve concurrency but increase lock-management overhead.

### Deadlocks

A deadlock occurs when transactions wait on one another in a cycle.

```
Transaction A holds Lock 1
        |
        v
Waits for Lock 2
        |
        v
Transaction B holds Lock 2
        |
        v
Waits for Lock 1
        |
        +---- Deadlock
```

**Handling strategies:**

- Deadlock detection
- Timeout
- Victim selection
- Consistent lock ordering
- Short transactions
- Reduced lock scope

### MVCC

**Multi-Version Concurrency Control:** Maintains multiple versions of records to support concurrent readers and writers.

**Simplified model:**

```
             Record Versions
                    |
          +---------+---------+
          |         |         |
          v         v         v
        V1        V2        V3
       Old       Newer     Latest
```

A transaction reads versions visible to its snapshot.

**Advantages:**

- Readers often avoid blocking writers.
- Supports snapshot-based reads.
- Useful for high-concurrency workloads.

**Costs:**

- Version storage
- Vacuuming or garbage collection
- Transaction metadata
- Long-running snapshot overhead

### Optimistic Concurrency Control

Assumes conflicts are relatively uncommon.

**Phases:**

1. Read
2. Compute and modify locally
3. Validate
4. Commit if no conflicting change; otherwise abort or retry

**Use cases:**

- Low-contention workloads
- Short transactions
- Version-based updates

**Recall:** *Transactions protect correctness; concurrency control decides how work overlaps.*

---

## 14.6 Database Recovery and Durability

### Write-Ahead Logging (WAL)

**Definition:** WAL requires relevant log records to be persisted before the corresponding data pages are written to durable storage.

**Purpose:**

- Recover committed changes
- Undo incomplete transactions where required
- Support crash recovery
- Support replication and point-in-time recovery in applicable systems

**Simplified write flow:**

```
        Transaction Update
               |
               v
          Generate WAL
               |
               v
       Persist Log Records
               |
               v
       Acknowledge Commit
               |
               v
      Write Data Pages Later
```

The exact acknowledgment policy depends on the DBMS's durability configuration.

### Checkpointing

A checkpoint records a recovery position and helps limit how much log history must be processed during recovery.

**Benefits:**

- Faster crash recovery
- Reduced recovery work
- Better log management

**Important:** A checkpoint is not necessarily a complete copy of the database.

### ARIES Recovery

ARIES is a recovery algorithm associated with write-ahead logging.

**Three main phases:**

1. Analysis
2. Redo
3. Undo

```
        Database Crash
              |
              v
           Analysis
              |
              v
             Redo
              |
              v
             Undo
              |
              v
       Database Recovered
```

**Analysis:**

- Identify active transactions.
- Reconstruct relevant transaction and dirty-page information.

**Redo:**

- Repeat logged actions as needed to restore database state.

**Undo:**

- Reverse the effects of incomplete transactions.

### Backup and Recovery

**Backup types:**

| Type         | Description                                |
| ------------ | ------------------------------------------ |
| Full         | Complete database backup                   |
| Incremental  | Changes since a previous backup            |
| Differential | Changes since a previous full backup       |
| Logical      | Export schema and logical records          |
| Physical     | Copy database files or storage structures  |
| Snapshot     | Point-in-time storage or database snapshot |

**Point-in-Time Recovery (PITR):**

Restore a base backup and replay logs to a desired time or log position.

### Recovery Objectives

- **RPO:** Maximum acceptable data loss, measured as a time interval.
- **RTO:** Maximum acceptable time to restore service.

**Example:** An RPO of five minutes means the recovery strategy aims to limit data loss to no more than five minutes of changes.

### Durability Considerations

Durability depends on:

- WAL configuration
- Storage write guarantees
- Replication policy
- Commit acknowledgment
- Backup integrity
- Hardware reliability
- Recovery testing

**Recall:** *WAL records changes; checkpoints reduce recovery work; backups protect against broader loss.*

---

## 14.7 Database Indexing and Storage Structures

### Indexing Fundamentals

**Definition:** An index is an auxiliary data structure that helps a database locate records without scanning an entire table.

**Without index:**

```
Search key
    |
    v
Scan Row 1
Scan Row 2
Scan Row 3
...
Scan Row N
```

Typical cost:

[\
O(N)\
]

**With a balanced tree index:**

```
           Root
          /    \
         v      v
      Internal Nodes
          |
          v
        Leaves
          |
          v
      Table Records
```

Typical lookup complexity:

[\
O(\log N)\
]

Actual performance depends on tree height, page I/O, caching, selectivity, and query execution.

### Index Types

| Index     | Use                                                       |
| --------- | --------------------------------------------------------- |
| B-tree    | Equality, range, sorting                                  |
| Hash      | Equality lookups                                          |
| Bitmap    | Low-cardinality analytical attributes                     |
| GiST      | Generalized search, geometric and specialized operators   |
| GIN       | Inverted indexing for arrays, JSONB, and full-text search |
| BRIN      | Large physically correlated tables                        |
| Full-text | Token-based document search                               |
| Spatial   | Geographic and geometric search                           |
| Composite | Multiple attributes                                       |
| Partial   | Only rows satisfying a predicate                          |
| Covering  | Contains all data needed for a query                      |
| Unique    | Enforces uniqueness                                       |

**DBMS differences matter:** Index types, operator support, and implementation details vary.

### B-Tree and B+ Tree

**B-tree:** Balanced multiway search tree with keys and associated values or references distributed across nodes.

**B+ tree:** Internal nodes primarily guide search; leaf nodes contain indexed values or record references and are commonly linked.

**Properties:**

- Balanced height
- Multiple keys per node
- Efficient page-based storage
- Predictable search depth
- Efficient range traversal in B+ tree implementations

**Simplified B+ tree:**

```
                 [30 | 60]
                /    |    \
               v     v     v
          [10,20] [30,40,50] [60,70,80]
              <------ Linked Leaves ------>
```

**Why B+ trees are useful:**

- High fan-out reduces tree height.
- Nodes map efficiently to storage pages.
- Range scans are efficient.
- They support ordered traversal.

### Hash Index

A hash function maps a key to a bucket.

[\
bucket=hash(key)\
]

**Advantages:**

- Efficient equality lookup
- Direct bucket access

**Limitations:**

- Not naturally ordered
- Poor for range queries
- Collisions require handling

### Composite Indexes

An index can cover multiple columns.

Example:

```
CREATE INDEX idx_orders_customer_date
ON orders(customer_id, order_date);
```

Column order matters.

A composite index on `(customer_id, order_date)` is generally most useful when queries constrain the leading column or a suitable prefix.

### Index Selectivity and Cardinality

**Selectivity:** How narrowly a predicate filters rows.

**Cardinality:** Number of distinct values or rows, depending on context.

Indexes are generally more attractive when they significantly reduce the number of rows or pages accessed, but the optimizer must consider total execution cost.

### Index Costs

Indexes improve selected reads but introduce:

- Additional storage
- Write amplification
- Insert/update/delete maintenance
- Cache pressure
- Vacuum or maintenance work
- More complex query planning

**Recall:** *An index is an optimization structure with a maintenance cost.*

### Heap and Clustered Storage

**Heap organization:** Records stored without a required logical ordering.

**Clustered organization:** Records or index entries arranged according to an ordering key, depending on DBMS architecture.

**Important:** The term "clustered index" differs across database products. It does not mean that every DBMS physically stores rows in exactly the same way.

---

## 14.8 Storage Engines and Database Internals

### Database Storage Engine

**Definition:** A storage engine manages how database records are organized, persisted, indexed, and retrieved.

**Responsibilities:**

- Page management
- Record layout
- Index structures
- Buffer management
- Logging
- Recovery
- Compression
- Space reclamation
- Concurrency coordination

### Database Pages

Databases commonly organize storage into fixed-size pages or blocks.

**Page contents may include:**

- Page header
- Slot directory
- Row data
- Free space
- Metadata
- Checksums

```
+-----------------------------+
| Page Header                 |
+-----------------------------+
| Slot Directory              |
+-----------------------------+
| Record 1                    |
+-----------------------------+
| Record 2                    |
+-----------------------------+
| Record 3                    |
+-----------------------------+
| Free Space                  |
+-----------------------------+
```

### Buffer Pool

The buffer pool caches database pages in memory.

**Read flow:**

```
Query
  |
  v
Buffer Pool
  |
  +---- Page Found? ---- Yes ---> Use Memory
  |
  No
  |
  v
Read from Storage
  |
  v
Cache Page
```

**Buffer management policies:**

- LRU
- Clock
- LRU-K
- Frequency-aware approaches
- Workload-specific replacement

### Page Eviction

When the buffer pool is full, a page may be evicted.

**Clean page:** Can generally be discarded without writing.

**Dirty page:** Has modifications that must be persisted according to the storage engine's durability and flushing rules.

### Heap File Organization

A heap file stores records without requiring a particular logical ordering.

**Advantages:**

- Simple insertion
- Flexible storage

**Disadvantages:**

- Searching without indexes may require scanning
- Physical ordering does not necessarily match query ordering

### Log-Structured Merge Trees

**Definition:** LSM trees are write-optimized storage structures that buffer writes in memory and organize persisted data into sorted files.

**Core components:**

- Memtable
- Write-ahead log
- Immutable memtable
- SSTables
- Compaction
- Bloom filters

```
          Write
            |
            v
          WAL
            |
            v
         Memtable
            |
         Flush
            |
            v
         SSTable
            |
            v
        Compaction
            |
            v
     Organized SSTables
```

**Read path:**

- Check memory structures.
- Check relevant SSTables.
- Use indexes and Bloom filters to avoid unnecessary reads.
- Merge results according to key/version rules.

**Compaction strategies:**

- Size-tiered
- Leveled
- Time-windowed
- Universal or implementation-specific strategies

**Advantages:**

- High write throughput
- Sequential write patterns
- Efficient ingestion workloads

**Costs:**

- Write amplification
- Read amplification
- Space amplification
- Compaction overhead

**Common implementations:**

- RocksDB
- LevelDB
- Apache Cassandra
- ScyllaDB

### B-Tree vs LSM Tree

| Aspect              | B-tree family                           | LSM tree                             |
| ------------------- | --------------------------------------- | ------------------------------------ |
| Primary design      | Balanced indexed structure              | Buffered and merged sorted data      |
| Reads               | Often efficient and predictable         | May consult multiple levels          |
| Writes              | In-place page and index maintenance     | Buffered writes and compaction       |
| Write amplification | Depends on page updates                 | Can be significant during compaction |
| Range queries       | Strong                                  | Supported through sorted files       |
| Typical use         | General-purpose transactional databases | Write-heavy storage systems          |

**Recall:** *B-trees organize updates in place; LSM trees buffer and merge updates.*

---

## 14.9 Query Planning and Optimization

### Query Processing Pipeline

A relational query passes through several stages.

```
       SQL Statement
             |
             v
        SQL Parser
             |
             v
       Abstract Syntax Tree
             |
             v
        Semantic Analysis
             |
             v
       Logical Query Plan
             |
             v
          Optimizer
             |
             v
       Physical Query Plan
             |
             v
       Execution Engine
             |
             v
          Results
```

**Stages:**

1. Parsing
2. Semantic analysis
3. Logical planning
4. Optimization
5. Physical planning
6. Execution
7. Result delivery

### Query Optimizer

**Definition:** The query optimizer selects an execution strategy expected to minimize query cost.

**Optimization approaches:**

- Rule-based optimization
- Cost-based optimization
- Heuristic optimization
- Adaptive query optimization

### Cost Model

Estimates resource consumption using factors such as:

- Disk I/O
- CPU
- Memory
- Network transfer
- Cardinality
- Selectivity
- Join size
- Sorting cost
- Index access cost

**Important:** An optimizer estimates cost. Its estimates can be inaccurate when statistics are stale or data distribution is skewed.

### Query Optimization Techniques

**1. Predicate pushdown**

Apply filters as close as possible to data sources.

**2. Projection pushdown**

Read only required columns.

**3. Join reordering**

Change join order to reduce intermediate result sizes.

**4. Index selection**

Use appropriate indexes where they reduce total cost.

**5. Partition pruning**

Avoid scanning partitions excluded by query predicates.

**6. Constant folding**

Evaluate constant expressions during planning.

**7. Common subexpression elimination**

Reuse repeated computation where safe.

**8. Subquery decorrelation**

Transform certain correlated subqueries into joins or other more efficient plans.

### Join Algorithms

| Algorithm              | Description                                       | Suitable conditions               |
| ---------------------- | ------------------------------------------------- | --------------------------------- |
| Nested-loop join       | Iterate over rows and search matching rows        | Small input or indexed inner side |
| Hash join              | Build hash table on one input, probe with another | Equality joins                    |
| Sort-merge join        | Sort inputs and merge matching keys               | Ordered inputs or large joins     |
| Index nested-loop join | Use index for repeated matching lookups           | Selective indexed join            |

### EXPLAIN and EXPLAIN ANALYZE

**EXPLAIN:** Displays a planned execution strategy.

**EXPLAIN ANALYZE:** Executes the query and reports actual execution statistics in supporting DBMSs.

Investigate:

- Sequential scans
- Index scans
- Bitmap scans
- Join methods
- Sort operations
- Estimated versus actual rows
- Buffer reads
- Execution time
- Memory and spill behavior

**Important:** `EXPLAIN ANALYZE` actually runs the query. Be careful with expensive or state-changing statements.

### Statistics

Optimizers depend on statistics such as:

- Row counts
- Distinct value counts
- Histograms
- Null fractions
- Correlations
- Most common values

**Stale statistics** can lead to poor execution plans.

**Recall:** *The optimizer chooses a plan using estimates; inspect the actual plan to verify it.*

---

## 14.10 Query Execution Engines

### Iterator Model

Also known as the Volcano execution model.

Each operator exposes a method conceptually equivalent to:

```
next() -> tuple or end
```

Operators request tuples from child operators.

```
       Result
          |
       Filter
          |
        Join
       /    \
    Scan A  Scan B
```

**Advantages:**

- Modular execution
- Composable operators
- Demand-driven processing

**Limitations:**

- Per-tuple function-call overhead
- Limited vectorization opportunities

### Vectorized Execution

Processes batches of tuples rather than one tuple at a time.

**Advantages:**

- Better CPU cache behavior
- Reduced function-call overhead
- SIMD-friendly operations
- Improved analytical throughput

```
Tuple-at-a-time:
Row -> Process -> Row -> Process

Vectorized:
Batch of Rows -> Process Batch -> Output Batch
```

### Code-Generated Execution

Some database engines compile query operations into specialized machine code.

**Benefits:**

- Reduced interpretation overhead
- Specialized execution paths
- Better instruction-level optimization

**Challenges:**

- Compilation overhead
- Code complexity
- Runtime compilation management

### Parallel Query Execution

A database may parallelize:

- Table scans
- Joins
- Aggregations
- Sorting
- Partition processing

**Challenges:**

- Worker coordination
- Data exchange
- Skew
- Memory contention
- Synchronization
- Parallel overhead

**Recall:** *Query execution models determine how plans become actual computation.*

---

## 14.11 NoSQL and Non-Relational Databases

### NoSQL Fundamentals

**Definition:** NoSQL describes a broad family of database systems that use data models beyond the traditional relational model or offer alternative approaches to schema, scaling, and access.

NoSQL commonly means "Not Only SQL."

**Motivations:**

- Flexible data models
- Horizontal scalability
- High-throughput workloads
- Specialized query patterns
- Distributed availability
- Large-scale ingestion

### NoSQL Categories

| Type          | Model               | Examples                  |
| ------------- | ------------------- | ------------------------- |
| Key-value     | Key → value         | Redis, DynamoDB           |
| Document      | JSON-like documents | MongoDB, CouchDB          |
| Wide-column   | Column families     | Cassandra, HBase          |
| Graph         | Nodes and edges     | Neo4j, JanusGraph         |
| Time-series   | Timestamped records | InfluxDB, VictoriaMetrics |
| Search engine | Inverted indexes    | OpenSearch, Elasticsearch |
| Vector        | Embeddings          | Milvus, Weaviate          |

### BASE

A commonly used description of some distributed NoSQL design tendencies:

- **Basically Available:** The system aims to remain responsive.
- **Soft State:** Replicated state may change over time as updates propagate.
- **Eventual Consistency:** Replicas converge when updates stop and communication resumes.

BASE is a conceptual contrast to strict ACID-oriented transaction design, not a universal definition of all NoSQL databases.

### SQL vs NoSQL

| Dimension      | Relational                             | NoSQL                                             |
| -------------- | -------------------------------------- | ------------------------------------------------- |
| Data model     | Tables and relations                   | Multiple models                                   |
| Schema         | Often explicitly defined               | Often flexible or model-specific                  |
| Relationships  | Joins and foreign keys                 | Embedded or application-managed relationships     |
| Transactions   | Strong relational transaction support  | Varies by product and model                       |
| Scaling        | Vertical and horizontal options        | Often designed for distributed scaling            |
| Query language | SQL                                    | Product-specific APIs and query languages         |
| Best fit       | Relational and transactional workloads | Workloads benefiting from specialized data models |

**Important:** Modern relational databases support JSON, replication, partitioning, and distributed extensions. Modern NoSQL systems may also support transactions and strong consistency.

### Key-Value Stores

**Model:** A key identifies a value.

```
"user:101" -> {"name":"Maya"}
"session:abc" -> session_data
"cache:product:42" -> product_data
```

**Operations:**

- GET
- SET
- DELETE
- EXPIRE
- INCREMENT
- Conditional updates

**Use cases:**

- Caching
- Sessions
- Counters
- Feature flags
- Distributed coordination
- Rate limiting

### Document Stores

**Model:** Store records as self-contained documents, commonly JSON or BSON-like structures.

**Example:**

```
{
  "customer_id": 101,
  "name": "Maya",
  "addresses": [
    {
      "city": "Kathmandu",
      "type": "home"
    }
  ]
}
```

**Advantages:**

- Flexible structures
- Natural mapping to application objects
- Nested data
- Useful document-level access

**Challenges:**

- Data duplication
- Document growth
- Cross-document relationships
- Schema evolution
- Multi-document transaction considerations

### Wide-Column Databases

**Model:** Organize data using partition keys, clustering keys, and column families or similar structures.

**Examples:**

- Cassandra
- ScyllaDB
- HBase

**Strengths:**

- Distributed write throughput
- Partition-oriented access
- Large-scale data storage

**Design principle:** Model tables around query patterns rather than assuming arbitrary relational joins.

### Graph Databases

**Model:** Data represented as nodes, edges, and properties.

```
       Person A
          |
       FRIEND_OF
          |
          v
       Person B
          |
       PURCHASED
          |
          v
       Product X
```

**Graph concepts:**

- Node / vertex
- Edge / relationship
- Property
- Label
- Path
- Traversal
- Degree
- Graph projection

**Query languages:**

- Cypher
- Gremlin
- SPARQL for RDF graphs

**Use cases:**

- Social networks
- Fraud detection
- Knowledge graphs
- Recommendation engines
- Dependency analysis
- Network topology

### Columnar Databases

**Row-oriented storage:**

```
Row 1: ID | Name | Age | City
Row 2: ID | Name | Age | City
Row 3: ID | Name | Age | City
```

**Column-oriented storage:**

```
ID:   1, 2, 3
Name: A, B, C
Age:  20, 30, 40
City: X, Y, Z
```

**Advantages:**

- Column pruning
- Efficient compression
- Vectorized processing
- Analytical aggregation performance

**Use cases:**

- Business intelligence
- Data analytics
- Log analysis
- Large-scale reporting

**Examples:** ClickHouse, DuckDB, Amazon Redshift.

**Important:** Apache Parquet is a columnar file format, not a database engine.

### Time-Series Databases

**Definition:** Databases optimized for timestamped measurements and events.

**Typical data:**

- Metric name
- Timestamp
- Value
- Labels or tags
- Metadata

**Use cases:**

- Infrastructure monitoring
- Industrial telemetry
- IoT
- Financial time series
- Application performance

**Concepts:**

- Retention policies
- Downsampling
- Time windows
- Aggregation
- Compression
- Cardinality
- Continuous queries

**Examples:** InfluxDB, TimescaleDB, VictoriaMetrics.

### Search Engines and Inverted Indexes

Search-oriented databases use structures designed for text retrieval.

**Inverted index:**

```
"database" -> Document 1, Document 4
"network"  -> Document 2, Document 4
"security" -> Document 1, Document 3
```

**Concepts:**

- Tokenization
- Stemming
- Stop words
- Term frequency
- Inverse document frequency
- Relevance scoring
- Fuzzy matching
- Faceted search

**Examples:** Elasticsearch, OpenSearch, Apache Solr.

### Vector Databases

**Definition:** Vector databases store numerical embeddings and support similarity search.

An embedding maps an object such as text, an image, or a document into a numerical vector.

Example:

[\
v=[0.12,0.87,-0.31,0.44,\ldots]\
]

**Similarity measures:**

- Cosine similarity
- Euclidean distance
- Dot product
- Manhattan distance

**Cosine similarity:**

[\
\cos(\theta)=\
\frac{A\cdot B}{|A||B|}\
]

**Approximate nearest-neighbor (ANN) algorithms:**

- HNSW
- IVF
- Product Quantization
- Annoy-style random projection trees
- ScaNN-style vector search methods

**Use cases:**

- Semantic search
- Retrieval-Augmented Generation (RAG)
- Recommendation
- Image similarity
- Deduplication
- Anomaly detection

**Examples:**

- Milvus
- Weaviate
- Qdrant
- pgvector
- FAISS
- Chroma

**Important distinction:** FAISS is a vector similarity search library, not a complete database management system.

### Multi-Model Databases

Support more than one data model in a common platform.

Examples:

- Relational + JSON
- Document + graph
- Key-value + search
- Relational + vector

**Trade-off:** Integrated models can simplify architecture but may not provide the best specialized performance for every workload.

**Recall:** *Choose the database model according to access patterns and consistency requirements.*

---

## 14.12 Distributed Databases

### Distributed Database Fundamentals

**Definition:** A distributed database stores and manages data across multiple network-connected nodes while presenting a coordinated data service.

**Core capabilities:**

- Replication
- Sharding
- Distributed transactions
- Consensus
- Failure recovery
- Distributed query processing
- Rebalancing

### Replication

**Leader-follower:**

```
          Leader
         /  |  \
        v   v   v
       F1  F2  F3
```

**Multi-leader:**

```
      Leader A <----> Leader B
          |                |
          v                v
        Follower          Follower
```

**Leaderless:**

Multiple replicas accept operations under a quorum or versioning strategy.

### Sharding

**Range partitioning:** Assign key ranges to nodes.

**Hash partitioning:** Use a hash function to distribute records.

**Directory partitioning:** Use metadata to map keys to nodes.

**Consistent hashing:** Reduce remapping when nodes change.

**Challenges:**

- Hotspots
- Cross-shard joins
- Rebalancing
- Metadata availability
- Cross-shard transactions
- Uneven storage growth

### Distributed SQL

Distributed SQL systems aim to preserve relational database capabilities across multiple nodes.

**Features may include:**

- SQL interface
- Distributed transactions
- Automatic partitioning
- Replication
- Consensus-based replication
- Horizontal scaling
- Fault tolerance

**Examples:**

- CockroachDB
- TiDB
- YugabyteDB
- Google Spanner

### Distributed Transaction Models

**Single-shard transaction:** All data involved is within one partition.

**Multi-shard transaction:** Transaction spans multiple partitions and may require distributed coordination.

**Distributed commit options:**

- Two-phase commit
- Consensus-based commit coordination
- Application-level sagas
- Transactional messaging patterns

### Distributed Query Processing

A distributed query engine may:

1. Parse the query.
2. Build a logical plan.
3. Identify data locations.
4. Push computation toward the data.
5. Execute local scans and joins.
6. Exchange intermediate results.
7. Aggregate final output.

**Distributed join strategies:**

- Broadcast join
- Shuffle hash join
- Sort-merge join
- Co-located join

### Global Consistency

A globally consistent database must coordinate operations across nodes or regions according to its consistency model.

**Techniques:**

- Consensus
- Quorum replication
- Distributed transactions
- Hybrid logical clocks
- TrueTime-like clock uncertainty mechanisms
- Transaction timestamps

**Trade-off:** Stronger cross-region guarantees may increase latency because communication must cross geographic distances.

### Distributed Database Examples

| System         | Model / focus                                                     |
| -------------- | ----------------------------------------------------------------- |
| Google Spanner | Globally distributed relational database                          |
| CockroachDB    | Distributed SQL                                                   |
| TiDB           | Distributed SQL with separation of compute and storage components |
| YugabyteDB     | Distributed SQL and NoSQL-compatible APIs                         |
| Cassandra      | Distributed wide-column                                           |
| ScyllaDB       | High-performance distributed wide-column                          |
| MongoDB        | Distributed document database                                     |
| FoundationDB   | Ordered key-value database with transactional foundation          |
| Vitess         | MySQL sharding and database orchestration                         |

**Recall:** *A distributed database combines data placement, replication, and coordination.*

---

## 14.13 OLTP, OLAP, and HTAP

### OLTP

**Online Transaction Processing:** Systems optimized for operational transactions.

**Characteristics:**

- Many short transactions
- High concurrency
- Frequent inserts and updates
- Point lookups
- Strong integrity requirements
- Low-latency responses

Examples:

- Banking operations
- Payment processing
- Inventory updates
- Order management
- User account management

### OLAP

**Online Analytical Processing:** Systems optimized for analytical queries over large datasets.

**Characteristics:**

- Complex queries
- Large scans
- Aggregations
- Historical analysis
- Reporting
- Data exploration

Examples:

- Business intelligence
- Fraud analytics
- Financial reporting
- Sales analysis
- Trend analysis

### OLTP vs OLAP

| Dimension       | OLTP                               | OLAP                          |
| --------------- | ---------------------------------- | ----------------------------- |
| Workload        | Transactions                       | Analytics                     |
| Query pattern   | Short and frequent                 | Complex and analytical        |
| Data            | Current operational state          | Historical and integrated     |
| Typical storage | Row-oriented                       | Often column-oriented         |
| Writes          | Frequent                           | Batch or streaming ingestion  |
| Latency goal    | Low per transaction                | Efficient large-scale queries |
| Users           | Applications and operational users | Analysts and decision-makers  |
| Example         | PostgreSQL                         | ClickHouse                    |

### HTAP

**Hybrid Transactional/Analytical Processing:** Supports transactional and analytical workloads in one database architecture or integrated system.

**Benefits:**

- Reduced data movement
- More current analytical data
- Fewer separate systems

**Challenges:**

- Resource contention
- Workload isolation
- Query interference
- Storage design
- Replication and consistency

**Examples:** TiDB and SingleStore offer HTAP-oriented capabilities. Other systems use different combinations of operational and analytical engines.

### Data Modeling for OLTP

Priorities:

- Normalized entities
- Referential integrity
- Transaction boundaries
- Constraints
- Efficient indexes
- Short transactions

### Data Modeling for OLAP

Priorities:

- Fact and dimension tables
- Denormalization
- Aggregates
- Columnar storage
- Partitioning
- Historical data
- Efficient scans

**Recall:** *OLTP changes business state; OLAP analyzes business history.*

---

## 14.14 Data Warehousing and Data Lakes

### Data Warehouse

**Definition:** A data warehouse is a centralized analytical repository that integrates data from multiple sources for reporting, analysis, and decision support.

**Characteristics:**

- Historical data
- Integrated datasets
- Analytical schema
- Data quality processes
- Query optimization for analytics

### Data Warehouse Architecture

```
       Operational Systems
       /       |       \
      v        v        v
   ERP       CRM      Payments
      \        |        /
       \       |       /
        v      v      v
        Ingestion Layer
                |
                v
          Staging Area
                |
                v
         Transformation
                |
                v
         Data Warehouse
                |
          +-----+-----+
          |           |
          v           v
        BI Tools   Data Science
```

### Dimensional Modeling

**Fact table:** Stores measurable business events or numeric metrics.

**Dimension table:** Stores descriptive attributes used to analyze facts.

**Example:**

```
            DIM_CUSTOMER
                  |
                  |
DIM_DATE ---- FACT_SALES ---- DIM_PRODUCT
                  |
                  |
             DIM_LOCATION
```

### Star Schema

A central fact table connects directly to dimension tables.

**Advantages:**

- Simple analytical queries
- Understandable structure
- Efficient dimensional filtering

### Snowflake Schema

Dimensions are normalized into related tables.

**Advantages:**

- Reduced dimension redundancy
- Better structured hierarchies

**Disadvantages:**

- More joins
- More complex analytical queries

### Fact Table Types

- Transaction fact
- Periodic snapshot fact
- Accumulating snapshot fact
- Factless fact

### Slowly Changing Dimensions

**SCD Type 0:** Preserve original value.

**SCD Type 1:** Overwrite old value.

**SCD Type 2:** Add a new version row to preserve history.

**SCD Type 3:** Store limited previous values in additional columns.

### Data Lake

**Definition:** A data lake stores large quantities of data in original or lightly processed forms, often using object storage.

**Data types:**

- Structured
- Semi-structured
- Unstructured

**Common formats:**

- CSV
- JSON
- Avro
- Parquet
- ORC
- Images
- Audio
- Video

**Schema-on-read:** Interpret data structure when reading or processing it.

### Data Lakehouse

**Definition:** A lakehouse combines data-lake storage flexibility with database-like table management and analytical capabilities.

**Common capabilities:**

- Open data formats
- ACID-style table transactions
- Schema enforcement and evolution
- Time travel
- Data versioning
- Batch and streaming access

**Table formats:**

- Apache Iceberg
- Delta Lake
- Apache Hudi

**Architecture:**

```
        Data Sources
             |
             v
        Ingestion
             |
             v
        Object Storage
             |
       +-----+-----+
       |     |     |
       v     v     v
     Bronze Silver Gold
       |     |     |
       +-----+-----+
             |
             v
       Table Metadata
             |
             v
      Analytics / ML / BI
```

**Medallion architecture:**

- Bronze: Raw or minimally processed data.
- Silver: Cleaned and validated data.
- Gold: Business-ready analytical data.

### Data Warehouse vs Data Lake vs Lakehouse

| Feature         | Warehouse                 | Lake                                 | Lakehouse                             |
| --------------- | ------------------------- | ------------------------------------ | ------------------------------------- |
| Primary purpose | Analytics                 | General-purpose raw storage          | Integrated analytics                  |
| Data format     | Managed analytical schema | Many formats                         | Open files with table metadata        |
| Schema          | Often schema-on-write     | Often schema-on-read                 | Both approaches                       |
| Transactions    | Database-managed          | Not inherent to basic object storage | Table-format dependent                |
| Workloads       | BI and OLAP               | ML, data science, archival           | BI, ML, analytics                     |
| Governance      | Mature warehouse controls | Requires additional governance       | Requires table and storage governance |

**Recall:** *Warehouse organizes analytics; lake stores raw data; lakehouse combines both approaches.*

---

## 14.15 Data Engineering and Pipelines

### Data Engineering Fundamentals

**Definition:** Data engineering builds and operates systems that collect, transport, validate, transform, store, and serve data.

**Pipeline stages:**

```
Sources
   |
   v
Ingestion
   |
   v
Validation
   |
   v
Transformation
   |
   v
Storage
   |
   v
Serving / Analytics
```

### ETL and ELT

**ETL:**

1. Extract
2. Transform
3. Load

Transformation occurs before loading into the target analytical store.

**ELT:**

1. Extract
2. Load
3. Transform

Raw data is loaded first and transformed inside the target platform.

| ETL                                                | ELT                                        |
| -------------------------------------------------- | ------------------------------------------ |
| Transform before loading                           | Transform after loading                    |
| Often uses dedicated transformation infrastructure | Uses target platform compute               |
| Useful for strict pre-load validation              | Useful for flexible analytical exploration |
| Can reduce raw-data exposure in target             | Preserves raw source data for reprocessing |

### Batch Processing

Processes accumulated data at intervals.

Examples:

- Daily settlement reports
- Nightly financial reconciliation
- Periodic warehouse ingestion
- Historical data transformation

### Stream Processing

Processes continuously arriving events.

Examples:

- Transaction monitoring
- Real-time dashboards
- IoT telemetry
- Fraud detection
- Operational alerting

### Data Orchestration

Orchestration coordinates pipeline execution and dependencies.

**Tools:**

- Apache Airflow
- Dagster
- Prefect
- Argo Workflows
- Temporal for durable workflow orchestration

**Concepts:**

- DAG
- Task
- Dependency
- Retry
- Schedule
- Backfill
- Catch-up
- Sensor
- SLA or deadline
- Idempotency

### Data Transformation

**Tools:**

- dbt
- Apache Spark
- SQL engines
- Flink
- Python data libraries

**Responsibilities:**

- Cleaning
- Standardization
- Deduplication
- Type conversion
- Enrichment
- Aggregation
- Data modeling

### Data Quality

Important dimensions:

- Accuracy
- Completeness
- Consistency
- Timeliness
- Validity
- Uniqueness
- Integrity

**Data quality checks:**

- Null checks
- Range checks
- Referential checks
- Uniqueness checks
- Schema validation
- Freshness checks
- Reconciliation

### Data Lineage

**Definition:** Data lineage records where data originated, how it was transformed, and where it is consumed.

```
Source Table
     |
     v
ETL Job
     |
     v
Warehouse Table
     |
     v
Dashboard
```

**Benefits:**

- Impact analysis
- Auditing
- Debugging
- Compliance
- Data governance

### Data Contracts

A data contract defines the expectations between a producer and consumer.

May specify:

- Schema
- Field meaning
- Data types
- Nullability
- Constraints
- Compatibility
- Ownership
- Delivery expectations
- Versioning

**Recall:** *Data engineering turns raw information into reliable, usable data products.*

---

## 14.16 Database Security and Governance

### Database Security Fundamentals

**Security objectives:**

- Confidentiality
- Integrity
- Availability
- Accountability
- Privacy
- Recoverability

### Authentication

Verifies the identity of a user, application, or service.

Methods:

- Username and password
- Certificate authentication
- Kerberos
- LDAP integration
- OAuth-based integration where supported
- Managed identities
- Hardware-backed identity

### Authorization

Determines what an authenticated identity may do.

**Common models:**

**DAC — Discretionary Access Control:** Owners or administrators grant permissions.

**MAC — Mandatory Access Control:** Access follows centrally enforced security labels and policy.

**RBAC — Role-Based Access Control:** Permissions are assigned to roles.

**ABAC — Attribute-Based Access Control:** Access decisions depend on subject, object, action, and environment attributes.

### Least Privilege

Give each identity only the permissions required for its responsibilities.

Example roles:

- Read-only analyst
- Application writer
- Database administrator
- Backup operator
- Audit reviewer

### SQL Injection

Occurs when untrusted input changes the structure or meaning of an SQL statement.

**Unsafe conceptual pattern:**

```
SQL = "SELECT ... WHERE name = '" + user_input + "'"
```

**Defenses:**

- Parameterized queries
- Prepared statements
- Safe query builders
- Input validation
- Least privilege
- Restricted database accounts
- Error handling that avoids leaking internals

**Important:** Escaping input manually is not a substitute for parameterized queries.

### Encryption

**At rest:**

- Disk encryption
- Database-native encryption
- Encrypted backups
- Key management

**In transit:**

- TLS
- Certificate validation
- Secure connection configuration

**Key management:**

- Centralized key management
- Hardware Security Modules (HSMs)
- Key rotation
- Separation of duties
- Access auditing

### Data Masking and Tokenization

**Masking:** Hide or transform sensitive values.

**Static masking:** Replace sensitive data in a dataset.

**Dynamic masking:** Present masked values according to access policy.

**Tokenization:** Replace sensitive values with tokens that map to protected original values.

**Pseudonymization:** Replace direct identifiers while preserving some ability to link records.

**Anonymization:** Transform data so individuals cannot reasonably be identified, subject to the relevant threat model.

### Auditing

Track:

- Authentication attempts
- Privileged access
- Schema changes
- Data modifications
- Permission changes
- Backup and recovery actions
- Administrative activity

### Database Governance

Governance includes:

- Data ownership
- Data classification
- Retention
- Data quality
- Access policies
- Lineage
- Privacy
- Regulatory compliance
- Secure deletion
- Backup and recovery policies

**Recall:** *Database security protects data, identities, operations, and auditability.*

---

## 14.17 Database Administration and Operations

### Database Administration

A Database Administrator (DBA) manages the availability, performance, security, and integrity of database systems.

**Responsibilities:**

- Installation and configuration
- Schema management
- User and role management
- Backup and recovery
- Performance tuning
- Index management
- Capacity planning
- Replication monitoring
- Patch management
- Incident response

### Connection Management

Database connections consume resources.

**Connection pooling:** Reuses established connections rather than opening a new connection for every request.

**Benefits:**

- Lower connection setup overhead
- Controlled connection counts
- Reduced authentication overhead
- Better resource utilization

**Risks:**

- Pool exhaustion
- Long-held transactions
- Idle connections
- Incorrect session state reuse
- Connection leaks

### Connection Pooling Tools

Examples:

- PgBouncer
- Pgpool-II
- HikariCP
- SQLAlchemy connection pools
- Application-specific pools

### Monitoring

**Important metrics:**

| Metric                  | Why it matters            |
| ----------------------- | ------------------------- |
| Query latency           | Application performance   |
| Transactions per second | Workload throughput       |
| Active connections      | Capacity and contention   |
| Lock waits              | Concurrency problems      |
| Deadlocks               | Transaction conflicts     |
| Buffer cache hit ratio  | Memory effectiveness      |
| Disk I/O                | Storage pressure          |
| WAL generation          | Write workload            |
| Replication lag         | Replica freshness         |
| Table bloat             | Storage inefficiency      |
| Slow queries            | Optimization candidates   |
| Vacuum activity         | Version cleanup           |
| Checkpoint duration     | Recovery and I/O behavior |

### Capacity Planning

Estimate:

- Data growth
- Index growth
- Transaction rate
- Peak concurrent connections
- Query complexity
- Backup storage
- WAL or log growth
- Replication overhead
- Recovery time
- Cache requirements

### Schema Migrations

A schema migration changes the database structure or data.

**Common changes:**

- Add columns
- Add indexes
- Change data types
- Add constraints
- Split tables
- Rename fields
- Backfill data

**Safe migration principles:**

- Prefer backward-compatible changes.
- Separate schema changes from application deployment where practical.
- Use expand-and-contract migrations.
- Avoid long blocking operations.
- Test against production-like data volumes.
- Have a rollback or forward-fix strategy.
- Monitor locks and replication lag.

**Expand-and-contract example:**

```
Phase 1: Add new nullable column
              |
              v
Phase 2: Application writes old + new fields
              |
              v
Phase 3: Backfill existing records
              |
              v
Phase 4: Application reads new field
              |
              v
Phase 5: Remove old field later
```

### Database High Availability

Common mechanisms:

- Primary-standby replication
- Automatic failover
- Quorum-based coordination
- Multi-zone deployment
- Connection routing
- Health checks
- Backup restoration

**Important:** Automatic failover does not guarantee zero data loss. The replication and commit acknowledgment policy determines the recovery characteristics.

### Backup Strategy

A reliable backup strategy should include:

- Scheduled backups
- Off-site or independent copies
- Encryption
- Retention policy
- Integrity checks
- Restore tests
- Access controls
- Immutable or protected backups

**Recall:** *A backup is only trustworthy after successful restoration testing.*

---

## 14.18 Database Programming and Application Integration

### Application–Database Interaction

Applications communicate with databases using:

- Native drivers
- Database wire protocols
- ORM frameworks
- Query builders
- Data access layers
- Stored procedures

```
       Application
            |
       Data Access Layer
            |
       Database Driver
            |
       Connection Pool
            |
            v
         Database
```

### Database Drivers

A database driver implements communication between an application and a database.

Examples:

- PostgreSQL: libpq, psycopg, tokio-postgres
- MySQL: Connector/C, MySQL Connector/Python
- SQLite: SQLite C API, Python sqlite3
- Redis: redis-py, redis-rs

### ORM

**Object-Relational Mapping:** Maps relational tables and records to programming-language objects.

Examples:

- SQLAlchemy
- Django ORM
- Hibernate
- Entity Framework
- Prisma
- Diesel
- SeaORM

**Benefits:**

- Abstraction
- Reusable query patterns
- Schema mapping
- Relationship handling
- Migration support

**Limitations:**

- Hidden query complexity
- N+1 query problems
- Performance overhead
- Abstraction leakage
- Difficult advanced queries

### N+1 Query Problem

A query retrieves a collection, then executes another query for each item.

```
1 query: Load 100 customers
100 queries: Load orders for each customer

Total: 101 queries
```

**Mitigations:**

- Eager loading
- Joins
- Batch queries
- Data loaders
- Explicit query planning

### Prepared Statements

A prepared statement separates SQL structure from parameter values.

**Benefits:**

- Protects against SQL injection when used correctly
- May reduce repeated parsing overhead
- Makes parameter types explicit

### Database Transactions in Applications

A robust application transaction should:

- Be short
- Have explicit boundaries
- Handle rollback
- Avoid unnecessary network calls while holding locks
- Handle serialization failures
- Use idempotency for retryable operations
- Preserve business invariants

### Connection Pooling and Async Programming

Asynchronous applications should avoid blocking their event loop with synchronous database operations.

**Patterns:**

- Async drivers
- Bounded connection pools
- Query timeouts
- Cancellation
- Backpressure
- Connection lifecycle management

### Language Ecosystem

| Language   | Common database tools                    |
| ---------- | ---------------------------------------- |
| C          | libpq, SQLite C API, MySQL Connector/C   |
| Rust       | sqlx, Diesel, SeaORM, tokio-postgres     |
| Python     | SQLAlchemy, psycopg, Django ORM, asyncpg |
| TypeScript | Prisma, TypeORM, Drizzle, node-postgres  |
| Java       | JDBC, Hibernate, jOOQ                    |
| Go         | database/sql, pgx, GORM                  |

**Recall:** *An ORM improves developer productivity, but SQL knowledge remains essential.*

---

## 14.19 Specialized and Modern Database Architectures

### In-Memory Databases

Store working data primarily in memory.

**Benefits:**

- Low access latency
- High throughput
- Efficient caching

**Challenges:**

- Memory cost
- Persistence requirements
- Recovery
- Replication
- Memory management

Examples:

- Redis
- SAP HANA
- SingleStore

**Important:** An in-memory database may still support persistence and disk-backed recovery.

### Embedded Databases

Run within an application process or local environment.

Examples:

- SQLite
- DuckDB
- RocksDB
- LMDB

**Use cases:**

- Mobile applications
- Desktop software
- Embedded systems
- Local caching
- Edge computing
- Analytical workloads

### Object Databases

Store objects and their relationships directly rather than requiring conventional relational mapping.

### NewSQL

**Definition:** A broad category describing systems that combine relational SQL interfaces and transaction semantics with distributed scalability.

**Goals:**

- SQL compatibility
- ACID transactions
- Horizontal scaling
- Fault tolerance
- Distributed execution

Examples:

- CockroachDB
- TiDB
- YugabyteDB

### Serverless Databases

Managed databases that abstract infrastructure provisioning and scaling.

**Characteristics may include:**

- Automatic capacity management
- Usage-based pricing
- Managed backups
- Automated failover
- On-demand compute

**Challenges:**

- Cold starts or resume delays
- Cost predictability
- Provider dependence
- Connection management
- Capacity limits

### Multi-Tenant Databases

A multi-tenant database serves multiple customers or organizations.

**Models:**

1. Shared database, shared schema.
2. Shared database, separate schemas.
3. Separate database per tenant.

| Model             | Advantages                    | Challenges                           |
| ----------------- | ----------------------------- | ------------------------------------ |
| Shared schema     | Low operational overhead      | Strong tenant isolation is essential |
| Separate schema   | Logical separation            | Schema migration complexity          |
| Separate database | Stronger isolation boundaries | Higher operational cost              |

**Tenant isolation considerations:**

- Row-level security
- Tenant-aware keys
- Query filtering
- Authorization
- Backup and restore boundaries
- Resource quotas
- Data residency

### HTAP and Operational Analytics

Modern systems increasingly combine transactional processing with analytical capabilities.

**Architectural strategies:**

- Shared storage with separate compute
- Columnar replicas
- Change-data-capture pipelines
- Materialized analytical views
- Workload isolation

### Database as a Service

Managed database services provide:

- Provisioning
- Backups
- Patching
- Monitoring
- Replication
- Scaling
- Failover
- Security integration

**Trade-offs:**

- Reduced operational burden
- Provider dependence
- Pricing complexity
- Service-specific limitations
- Data portability concerns

**Recall:** *Database architecture follows workload, deployment, and operational constraints.*

---

## 14.20 Database Design for Fintech and Payment Systems

### Payment Data Architecture

Financial transaction systems require strict attention to:

- Atomicity
- Consistency
- Auditability
- Idempotency
- Traceability
- Security
- Reconciliation
- Durability

**Example architecture:**

```
              Payment Terminal
                     |
                     v
                API Gateway
                     |
                     v
              Payment Service
                     |
             +-------+-------+
             |               |
             v               v
        Transaction DB    Message Broker
             |               |
             v               v
         Ledger DB       Settlement Service
             |               |
             v               v
        Audit Records   Reconciliation
```

### Transaction Data Modeling

Typical entities:

- Merchant
- Terminal
- Customer or card reference
- Transaction
- Authorization
- Capture
- Refund
- Reversal
- Settlement
- Batch
- Ledger entry
- Reconciliation record

**Important:** A transaction record and a ledger entry serve different purposes. A transaction describes a business operation; ledger entries represent accounting effects.

### Double-Entry Bookkeeping

Every accounting transaction produces balanced debit and credit entries.

[\
\sum Debits=\sum Credits\
]

**Example:**

```
Transaction: Transfer 100

Account A: Debit 100
Account B: Credit 100

Total Debits  = 100
Total Credits = 100
```

The accounting model must define account direction and balance semantics consistently.

### Immutable Financial Records

A common design is to preserve posted financial entries and correct mistakes through compensating entries rather than silently rewriting historical records.

**Benefits:**

- Audit trail
- Reconciliation
- Historical reconstruction
- Clear correction history

### Idempotent Payment Processing

A client may retry after a timeout without knowing whether the original operation succeeded.

**Design:**

- Assign a unique idempotency key.
- Persist the key with the transaction result.
- Enforce uniqueness within the correct business scope.
- Return the previous result for a duplicate request.
- Define behavior for concurrent duplicate requests.

### Transaction State Machine

A payment transaction may move through controlled states.

```
          INITIATED
              |
              v
          AUTHORIZED
              |
              v
           CAPTURED
              |
              v
          SETTLEMENT
              |
              v
           SETTLED
```

Alternative outcomes may include:

- Declined
- Failed
- Reversed
- Refunded
- Expired
- Disputed

**Important:** Real payment lifecycle states and transitions depend on the payment protocol, acquirer, processor, and business rules.

### Reconciliation

Reconciliation compares records across systems.

Examples:

- Terminal vs gateway
- Gateway vs acquirer
- Acquirer vs issuer
- Transaction records vs settlement files
- Internal ledger vs bank statement

**Typical matching fields:**

- Transaction reference
- Retrieval reference
- Merchant ID
- Terminal ID
- Amount
- Currency
- Transaction date
- Settlement batch
- Status

**Recall:** *Financial databases must preserve history, balance, identity, and traceability.*

---

## 14.21 Practical Database Labs

### Lab 1 — Relational Modeling

**Tools:** PostgreSQL and pgAdmin or DBeaver.

Create:

- Customers
- Products
- Orders
- Order items

Practice:

- Primary keys
- Foreign keys
- Constraints
- One-to-many relationships
- Many-to-many relationships
- ER diagrams

### Lab 2 — SQL Fundamentals

Practice:

- SELECT
- INSERT
- UPDATE
- DELETE
- JOIN
- GROUP BY
- HAVING
- Subqueries
- CTEs
- Window functions

**Objective:** Become comfortable translating business questions into SQL.

### Lab 3 — Normalization

Create a deliberately denormalized table.

Identify:

- Repeating groups
- Partial dependencies
- Transitive dependencies
- Insertion anomalies
- Update anomalies
- Deletion anomalies

Normalize to 3NF and examine whether BCNF is needed.

### Lab 4 — Transactions and Isolation

Open two database sessions.

Test:

- Dirty reads where supported
- Non-repeatable reads
- Phantom reads
- Lost updates
- Deadlocks
- Serializable transaction failures

Record the behavior under each isolation level.

### Lab 5 — Indexing and Query Plans

Create a large test table.

Experiment:

- Sequential scan
- B-tree index
- Composite index
- Partial index
- Covering index
- Query selectivity

Use `EXPLAIN` and `EXPLAIN ANALYZE`.

Compare:

- Estimated rows
- Actual rows
- Execution time
- Buffer reads
- Query plan changes

### Lab 6 — PostgreSQL Internals

Explore:

- System catalogs
- Buffer cache
- WAL
- Checkpoints
- MVCC
- Vacuum
- Autovacuum
- Replication slots
- Query statistics

### Lab 7 — Redis

Implement:

- Cache-aside
- Session storage
- TTL expiration
- Atomic counters
- Sorted sets
- Pub/sub
- Streams

Study eviction policies and persistence options.

### Lab 8 — Document Database

Use MongoDB.

Practice:

- Documents
- Embedded objects
- References
- Indexes
- Aggregation pipelines
- Schema validation
- Replica sets

### Lab 9 — Distributed Database

Use Cassandra, CockroachDB, or TiDB.

Explore:

- Partitioning
- Replication
- Node failure
- Consistency configuration
- Query routing
- Rebalancing

### Lab 10 — Data Warehouse

Use DuckDB and Parquet.

Practice:

- Import CSV
- Query Parquet
- Aggregation
- Window functions
- Star schema
- Analytical query plans

### Lab 11 — Data Engineering

Build a small pipeline:

```
CSV / API
    |
    v
Ingestion
    |
    v
Validation
    |
    v
Transformation
    |
    v
PostgreSQL / Parquet
    |
    v
Analytical Query
```

Tools:

- Python
- PostgreSQL
- DuckDB
- dbt
- Airflow or Prefect

### Lab 12 — Vector Search and RAG

Use PostgreSQL with pgvector or Qdrant.

Implement:

- Document ingestion
- Chunking
- Embedding generation
- Vector storage
- Similarity search
- Metadata filtering
- Retrieval evaluation

Compare:

- Exact nearest-neighbor search
- Approximate nearest-neighbor search
- Recall and latency

### Lab 13 — Backup and Recovery

Practice:

- Full backup
- Logical backup
- Physical backup
- WAL archiving
- Point-in-time recovery
- Restore verification

Document measured RPO and RTO.

### Lab 14 — Secure Database Application

Build an application using parameterized queries.

Test:

- Role separation
- Least privilege
- TLS connections
- SQL injection defenses
- Secret management
- Audit logging
- Backup protection

**Safety:** Use isolated development databases and synthetic data. Do not run destructive experiments against production databases.

---

## 14.22 Database Tools and Ecosystem

### Relational DBMS

| Tool        | Main focus                           |
| ----------- | ------------------------------------ |
| PostgreSQL  | Advanced open-source relational DBMS |
| MySQL       | Relational DBMS                      |
| MariaDB     | MySQL-compatible relational DBMS     |
| SQLite      | Embedded relational database         |
| DuckDB      | Embedded analytical database         |
| Firebird    | Relational database                  |
| CockroachDB | Distributed SQL                      |
| TiDB        | Distributed SQL                      |
| YugabyteDB  | Distributed SQL                      |

### NoSQL and Specialized Databases

| Tool            | Main focus                              |
| --------------- | --------------------------------------- |
| Redis           | Key-value and in-memory data structures |
| MongoDB         | Document database                       |
| Cassandra       | Wide-column database                    |
| ScyllaDB        | High-performance wide-column database   |
| Neo4j           | Graph database                          |
| ArangoDB        | Multi-model database                    |
| InfluxDB        | Time-series database                    |
| VictoriaMetrics | Time-series monitoring database         |
| ClickHouse      | Columnar analytical database            |
| OpenSearch      | Search and analytics                    |
| Qdrant          | Vector database                         |
| Milvus          | Vector database                         |
| Weaviate        | Vector database                         |
| FoundationDB    | Transactional key-value database        |

### Database Administration Tools

- pgAdmin
- DBeaver
- DataGrip
- Adminer
- phpMyAdmin
- RedisInsight
- MongoDB Compass
- Percona Toolkit
- pgBackRest
- WAL-G
- PgBouncer
- Pgpool-II

### Data Engineering Tools

- Apache Airflow
- Dagster
- Prefect
- dbt
- Apache Spark
- Apache Flink
- Kafka
- Debezium
- Trino
- DuckDB
- Apache Iceberg
- Delta Lake
- Apache Hudi
- Great Expectations
- Soda Core

### Observability Tools

- Prometheus
- Grafana
- OpenTelemetry
- Jaeger
- Loki
- Elastic Stack
- pg_stat_statements
- Percona Monitoring and Management

---

## 14.23 Advanced Research and Modern Frontiers

### Vector Search and AI-Native Databases

Database systems increasingly support embedding storage and similarity search.

**Research directions:**

- Hybrid keyword and vector retrieval
- Filtered ANN search
- Vector compression
- Distributed vector indexing
- Multi-vector representations
- Multimodal search
- Retrieval quality evaluation
- Vector index maintenance

**Challenge:** High-dimensional similarity search must balance recall, latency, memory, and index construction cost.

### AI-Assisted Query Optimization

Machine learning can support:

- Cardinality estimation
- Index selection
- Query plan selection
- Workload forecasting
- Configuration tuning
- Anomaly detection
- Automated diagnosis

**Research challenge:** Learned optimizers must generalize across changing data distributions and workloads while maintaining predictable behavior.

### Learned Indexes

Use machine-learning models to predict the position of keys in an ordered dataset.

**Concept:**

```
Search Key
    |
    v
Learned Model
    |
    v
Predicted Position
    |
    v
Local Search / Correction
```

**Potential benefits:**

- Reduced index memory in selected workloads
- Efficient lookup under suitable distributions

**Limitations:**

- Distribution changes
- Model maintenance
- Worst-case guarantees
- Workload dependence

### Relational Deep Learning

Research combines relational database structures with machine learning.

**Areas:**

- Learning over tables
- Learning over relational graphs
- Join-aware learning
- Database-native machine learning
- Graph neural networks
- Tabular foundation models

### State-Space Models for Relational Learning

Selective state-space models are an active research direction in sequence and structured-data learning.

Some research explores using state-space architectures to process serialized relational information with linear-time sequence computation under particular assumptions.

**Important distinction:** Linear-time sequence processing does not automatically imply linear-time arbitrary relational query execution. Relational serialization, schema representation, dynamic gating, joins, and data access can introduce additional complexity.

Ramba and similar research directions should be treated as experimental relational-learning approaches rather than established replacements for relational database engines.

### Autonomous Database Management

Potential capabilities:

- Automatic indexing
- Workload-aware configuration
- Automated query tuning
- Predictive scaling
- Failure detection
- Automated backup validation
- Anomaly diagnosis

**Risks:**

- Incorrect automatic changes
- Unexplained optimization decisions
- Workload drift
- Security implications
- Excessive resource consumption

### Cloud-Native Database Architecture

Trends:

- Compute-storage separation
- Disaggregated storage
- Serverless scaling
- Shared-nothing architecture
- Distributed transaction engines
- Multi-region replication
- Object-storage-backed databases

### Data Mesh

**Definition:** An organizational and architectural approach treating analytical data as domain-owned products.

**Core principles:**

- Domain-oriented ownership
- Data as a product
- Self-service data platform
- Federated computational governance

### Data Fabric

A data fabric provides an integrated approach to data discovery, integration, governance, and access across different environments.

**Difference:**

- Data mesh emphasizes organizational ownership and domain responsibilities.
- Data fabric emphasizes integrated technical capabilities and data connectivity.

### Privacy-Preserving Data Systems

Research and technologies include:

- Differential privacy
- Secure multi-party computation
- Homomorphic encryption
- Trusted execution environments
- Federated learning
- Privacy-preserving query processing

**Recall:** *Modern databases increasingly combine storage, analytics, AI, governance, and distributed execution.*

---

## 14.24 Mastery Checklist

### Foundations and Relational Theory

- Explain DBMS architecture and responsibilities.
- Distinguish schema, instance, table, tuple, and attribute.
- Explain the relational model.
- Identify primary, foreign, candidate, composite, and surrogate keys.
- Explain integrity constraints.
- Understand Codd's rules.
- Apply relational algebra operations.
- Distinguish relational algebra from relational calculus.

### SQL and Database Design

- Use DDL, DML, DQL, DCL, and TCL.
- Write joins and subqueries.
- Use aggregates and window functions.
- Explain SQL NULL semantics.
- Design views and materialized views.
- Model entities and relationships.
- Explain functional dependencies.
- Normalize through 3NF and BCNF.
- Understand 4NF and 5NF.
- Apply denormalization where justified.

### Transactions and Internals

- Explain ACID.
- Compare isolation levels.
- Understand dirty reads, phantoms, and write skew.
- Explain 2PL and MVCC.
- Understand optimistic concurrency control.
- Identify and resolve deadlocks.
- Explain WAL, checkpoints, and ARIES.
- Design backup and recovery strategies.

### Indexing and Query Execution

- Explain B-tree and B+ tree structures.
- Compare B-tree and LSM storage.
- Understand hash, bitmap, GIN, GiST, and BRIN indexes.
- Design composite and partial indexes.
- Read execution plans.
- Understand cardinality and selectivity.
- Compare nested-loop, hash, and merge joins.
- Explain iterator and vectorized execution.

### NoSQL and Distributed Databases

- Compare key-value, document, wide-column, and graph databases.
- Explain time-series and vector databases.
- Understand BASE and consistency trade-offs.
- Explain replication and sharding.
- Understand distributed SQL.
- Describe distributed query processing.
- Compare OLTP, OLAP, and HTAP.

### Analytics and Data Engineering

- Design a star schema.
- Compare star and snowflake schemas.
- Explain data lakes and lakehouses.
- Compare ETL and ELT.
- Design batch and streaming pipelines.
- Explain orchestration and data lineage.
- Implement data quality checks.
- Understand data contracts.

### Security and Administration

- Apply least privilege.
- Prevent SQL injection.
- Understand database encryption.
- Explain masking and tokenization.
- Configure backup and recovery.
- Understand connection pooling.
- Monitor query performance.
- Plan safe schema migrations.
- Test restore and failover procedures.

### Applied Engineering

- Design a transactional application schema.
- Implement idempotent operations.
- Model immutable financial records.
- Understand double-entry accounting.
- Design reconciliation data structures.
- Build a data pipeline.
- Implement vector search.
- Evaluate database performance and reliability.

---

## 14.25 Quick Revision

| Concept              | Key idea                                             |
| -------------------- | ---------------------------------------------------- |
| DBMS                 | Software for managing data                           |
| Relational model     | Data represented as relations                        |
| Primary key          | Unique row identity                                  |
| Foreign key          | Referential relationship                             |
| Relational algebra   | Formal operations over relations                     |
| SQL                  | Declarative relational query language                |
| Normalization        | Reduce redundancy and anomalies                      |
| 1NF                  | Atomic values                                        |
| 2NF                  | No partial dependency of non-prime attributes        |
| 3NF                  | Remove inappropriate transitive dependencies         |
| BCNF                 | Every non-trivial determinant is a superkey          |
| ACID                 | Atomicity, Consistency, Isolation, Durability        |
| 2PL                  | Growing and shrinking lock phases                    |
| MVCC                 | Multiple visible record versions                     |
| WAL                  | Log before corresponding data-page persistence       |
| ARIES                | Analysis, Redo, Undo                                 |
| B-tree               | Balanced multiway search structure                   |
| B+ tree              | Ordered leaf-oriented index                          |
| LSM tree             | Write-optimized sorted storage                       |
| Index                | Auxiliary lookup structure                           |
| Query optimizer      | Chooses an execution plan                            |
| Predicate pushdown   | Filter early                                         |
| Vectorized execution | Process batches                                      |
| NoSQL                | Alternative non-relational data models               |
| BASE                 | Availability, soft state, eventual consistency       |
| Key-value            | Key maps to value                                    |
| Document DB          | JSON-like document storage                           |
| Graph DB             | Nodes and relationships                              |
| Columnar DB          | Column-oriented analytical storage                   |
| Time-series DB       | Timestamped data                                     |
| Vector DB            | Embedding similarity search                          |
| Distributed SQL      | Relational database across nodes                     |
| OLTP                 | Operational transactions                             |
| OLAP                 | Analytical processing                                |
| HTAP                 | Transactional and analytical workloads               |
| Data warehouse       | Integrated analytical repository                     |
| Data lake            | Flexible raw-data storage                            |
| Lakehouse            | Data-lake storage with table-management capabilities |
| ETL                  | Extract, transform, load                             |
| ELT                  | Extract, load, transform                             |
| CDC                  | Capture database changes                             |
| Data lineage         | Track data origin and transformations                |
| Connection pool      | Reuse database connections                           |
| Idempotency          | Repeated operation has same effect                   |
| Double-entry ledger  | Debits equal credits                                 |
| RPO                  | Acceptable data-loss interval                        |
| RTO                  | Acceptable recovery time                             |

### Essential Equations

**Functional dependency:**

[\
X\rightarrow Y\
]

**B-tree search complexity:**

[\
O(\log N)\
]

**Hash lookup average complexity:**

[\
O(1)\
]

Under suitable hashing assumptions; worst-case behavior can be worse.

**ACID transaction isolation:** No single universal equation; guarantees depend on the selected isolation model.

**Cosine similarity:**

[\
\cos(\theta)=\frac{A\cdot B}{|A||B|}\
]

**Double-entry accounting:**

[\
\sum Debits=\sum Credits\
]

**Data availability:**

[\
Availability=\frac{Uptime}{Uptime+Downtime}\
]

---

## 14.26 Transition to the Next Topic

**Next: 15 · SOFTWARE ENGINEERING**

Database engineering provides the foundations for reliable data storage, transaction processing, query optimization, and data platforms. Software engineering builds on these capabilities to develop maintainable, testable, secure, and evolvable software systems.

The next topic explores:

- Software development life cycle (SDLC)
- Requirements engineering
- Software architecture and design
- Design principles and patterns
- Modularization and component design
- Version control and Git
- Testing strategies and automation
- Continuous integration and delivery
- DevOps and platform engineering
- Agile and project management
- Code quality and maintainability
- Software security engineering
- Documentation and technical governance
- Reliability and software evolution

**Core transition:** From managing persistent data to engineering complete software systems that use it reliably.

Add database consistency modelsAdd a database comparison matrix