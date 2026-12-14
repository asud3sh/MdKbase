# **Volume I — Data Science**

# **Chapter 09 — Data Engineering and Computational Infrastructure**

Data engineering is the discipline of designing, building, operating, and maintaining systems that make data available, reliable, scalable, and usable.

It connects software engineering, databases, distributed systems, cloud infrastructure, statistical computing, and machine learning.

Data science focuses on extracting knowledge from data. Data engineering builds the infrastructure that makes this possible.

The central question of this chapter is:

**How do we design reliable, scalable, efficient, and maintainable computational systems for processing data, from small datasets to globally distributed data platforms?**

## **09.01 — Foundations and Evolution of Data Engineering**

Data engineering emerged from the evolution of database administration, data warehousing, distributed computing, and large-scale analytical systems.

### **A. What is data engineering?**

Data engineering encompasses:

- Data acquisition.
- Data ingestion.
- Data transformation.
- Data storage.
- Data integration.
- Data orchestration.
- Data serving.
- Data quality.
- Infrastructure management.
- Reliability and observability.

Its objective is to provide trustworthy data to downstream systems.

### **B. Evolution of data engineering**

| Period      | Major development                                        |
| ----------- | -------------------------------------------------------- |
| 1960s–1970s | File processing and hierarchical databases               |
| 1970s–1980s | Relational databases and SQL                             |
| 1990s       | Data warehouses and ETL                                  |
| 2000s       | Distributed storage and Hadoop                           |
| 2010s       | Cloud data platforms and Spark                           |
| Late 2010s  | Streaming, lakehouses, and data orchestration            |
| 2020s       | Data mesh, real-time analytics, AI-native infrastructure |

### **C. Data engineering versus related disciplines**

| Discipline                   | Primary responsibility                                  |
| ---------------------------- | ------------------------------------------------------- |
| Software engineering         | Build software applications                             |
| Data engineering             | Build and maintain data infrastructure                  |
| Data science                 | Analyze data and extract knowledge                      |
| Machine learning engineering | Develop and operationalize ML systems                   |
| Database administration      | Manage database availability and performance            |
| Platform engineering         | Provide reusable infrastructure and developer platforms |
| Analytics engineering        | Transform and model data for analytical consumption     |

These responsibilities overlap in many organizations.

### **D. Data engineering lifecycle**

A typical lifecycle includes:

1. Generate or acquire data.
2. Ingest data.
3. Store raw data.
4. Validate and transform.
5. Integrate datasets.
6. Publish curated data products.
7. Serve analytical and operational consumers.
8. Monitor and maintain the platform.

### **E. Modern data engineering principles**

- Reliability over fragile complexity.
- Automation over manual operation.
- Reproducibility.
- Idempotent processing.
- Observable pipelines.
- Data contracts.
- Version-controlled infrastructure.
- Security by design.
- Cost-aware architecture.
- Separation of storage and computation where appropriate.

## **09.02 — Data Engineering Lifecycle and Architecture**

A data platform is a collection of interconnected systems that move data from source applications to analytical and operational consumers.

### **A. Core architecture layers**

**Source layer**

Applications, databases, APIs, sensors, external datasets

**Ingestion layer**

CDC, batch extraction, streaming, message brokers

**Storage layer**

Databases, object storage, lakehouse, warehouse

**Processing layer**

Transformation, aggregation, enrichment, validation

**Serving layer**

SQL, APIs, dashboards, feature stores, ML datasets

**Cross-cutting platform services**

Security

Governance

Orchestration

Monitoring

Metadata

Quality

Lineage

Cost management

### **B. Data architecture patterns**

**1. Lambda architecture**

Combines:

- Batch processing for accurate historical results.
- Stream processing for low-latency results.
- A serving layer that combines both outputs.

Its complexity comes from maintaining separate batch and streaming implementations.

**2. Kappa architecture**

Uses a streaming-first architecture, with historical data reprocessed through the same stream-processing logic when necessary.

It can simplify processing but requires robust event retention and replay capabilities.

**3. Lakehouse architecture**

Combines object-storage flexibility with transactional table management and analytical processing.

**4. Event-driven data architecture**

Systems communicate through events rather than relying exclusively on direct synchronous calls.

### **C. Architectural selection**

Choose according to:

- Latency requirements.
- Data volume.
- Historical reprocessing needs.
- Operational complexity.
- Consistency requirements.
- Availability requirements.
- Team capabilities.
- Infrastructure costs.

There is no universally optimal architecture.

## **09.03 — Distributed Systems Foundations**

Distributed systems consist of multiple independent computing nodes that communicate through a network to accomplish a common task.

They are fundamental to large-scale data processing.

### **A. Why distributed computing?**

A single machine has finite:

- CPU capacity.
- Memory.
- Storage.
- Network bandwidth.
- Processing throughput.

Distributed systems divide work across multiple machines.

Benefits:

- Horizontal scalability.
- Parallel processing.
- Fault isolation.
- Increased aggregate capacity.
- Geographic distribution.

Costs:

- Network latency.
- Partial failures.
- Coordination complexity.
- Data consistency challenges.
- Distributed debugging.
- Operational overhead.

### **B. Core concepts**

**Node:** An individual computing participant.

**Cluster:** A group of connected nodes.

**Partition:** A division of data or workload.

**Replication:** Maintaining copies of data across nodes.

**Sharding:** Dividing data across multiple storage nodes.

**Coordination:** Managing distributed activities and shared state.

**Consensus:** Reaching agreement among distributed participants under specified failure assumptions.

### **C. Horizontal and vertical scaling**

| Vertical scaling                           | Horizontal scaling                    |
| ------------------------------------------ | ------------------------------------- |
| Increase machine resources                 | Add more machines                     |
| Simpler application architecture initially | Requires distributed coordination     |
| Hardware limits eventually apply           | Can provide larger aggregate capacity |
| May require downtime                       | Can support rolling expansion         |

### **D. CAP theorem**

The CAP theorem describes trade-offs in distributed data systems during a network partition.

The three properties are:

- Consistency.
- Availability.
- Partition tolerance.

When a partition occurs, a distributed system cannot guarantee both strong consistency and availability in the classical CAP formulation.

In practice, distributed systems make nuanced decisions about consistency, availability, and recovery.

CAP should not be interpreted as a universal rule that a database permanently chooses only two of three properties.

### **E. Data consistency models**

- Strong consistency.
- Eventual consistency.
- Causal consistency.
- Read-your-writes consistency.
- Monotonic reads.
- Session consistency.

Different workloads require different guarantees.

For example, payment authorization and ledger operations may require stronger correctness guarantees than analytical dashboards that tolerate delayed updates.

### **F. Distributed failure modes**

- Node failure.
- Network partition.
- Packet loss.
- Message duplication.
- Message reordering.
- Clock skew.
- Partial writes.
- Resource exhaustion.
- Split-brain conditions.

Reliable systems must expect failures rather than assume they will not occur.

## **09.04 — Batch Processing and Large-Scale Computation**

Batch processing executes operations over finite collections of data.

It is widely used for historical analysis, periodic reporting, data transformation, and large-scale model preparation.

### **A. Batch processing lifecycle**

1. Collect data.
2. Divide data into manageable units.
3. Execute processing tasks.
4. Aggregate results.
5. Persist outputs.
6. Validate completion.

### **B. MapReduce**

MapReduce is a distributed programming model designed for large-scale data processing.

Two primary stages:

**Map:** Transform input records into intermediate key-value pairs.

**Reduce:** Aggregate or combine values associated with the same key.

Conceptual example:

Input:

```
Transaction A: NPR 100
Transaction B: NPR 200
Transaction C: NPR 150
```

Map:

```
("NPR", 100)
("NPR", 200)
("NPR", 150)
```

Reduce:

```
("NPR", 450)
```

### **C. Hadoop ecosystem**

Major components:

- HDFS: Distributed file storage.
- YARN: Cluster resource management.
- MapReduce: Distributed processing.
- Hive: SQL-oriented data warehouse capabilities.
- HBase: Distributed column-family database.

Hadoop helped establish large-scale distributed data processing.

### **D. Apache Spark**

[Apache Spark Architecture Explained](https://images.openai.com/static-rsc-4/Ld1ujnd0gwlrmHmfMddqGJT3iUmZm3HK6IK33JsUkpqhTv8T9KgDuQqOLTuuuVdIaHryf-i4yTgMcxgNT1eqiNzXq0lPnVwGV3Qy7zy0U9drLCcgu0ztvn2A0S2DVV_pyVlWV0SCrbHklN7mFoec3OGrNtDuNTCldS8RGkh3y3M?purpose=inline)

**Apache Spark**

Unified engine for distributed batch processing, SQL, streaming, and machine learning workloads.

[Official project website](https://spark.apache.org/?utm_source=chatgpt.com)

Important capabilities:

- Distributed DataFrames.
- Spark SQL.
- Structured Streaming.
- Distributed execution.
- In-memory computation.
- Partitioned processing.
- Fault recovery through lineage and execution mechanisms.

### **E. Execution concepts**

Spark applications involve:

- Driver.
- Executors.
- Jobs.
- Stages.
- Tasks.
- Transformations.
- Actions.
- DAG execution.

A transformation describes an operation. An action triggers execution and produces a result or external effect.

### **F. When to use batch processing**

Good use cases:

- Daily settlement analysis.
- Monthly reporting.
- Historical energy forecasting.
- Large-scale feature engineering.
- Training dataset generation.
- Research data preparation.

## **09.05 — Distributed Processing Frameworks: Hadoop, Spark, and Alternatives**

Distributed processing frameworks abstract the complexity of executing computation across multiple machines.

They provide scheduling, parallelism, fault recovery, and data management capabilities.

### **A. Framework comparison**

| Technology       | Main purpose                                  |
| ---------------- | --------------------------------------------- |
| Hadoop MapReduce | Distributed batch processing                  |
| Apache Spark     | General distributed analytics                 |
| Apache Flink     | Stateful stream and batch processing          |
| Dask             | Parallel Python computation                   |
| Ray              | Distributed Python and AI workloads           |
| Apache Beam      | Unified batch and streaming programming model |
| DuckDB           | High-performance local analytical SQL         |
| Polars           | Fast DataFrame processing                     |
| Trino            | Distributed SQL query engine                  |

### **B. Apache Flink**

[I had the honor of designing this Apache squirrel for an Apache product named Flink.](https://images.openai.com/static-rsc-4/H_dnOI45WeGfuZbJNO8CxqQcbNNM4UiInwrHtdq_XsbXM_ji6kB5fD2wO3s7ksp8E7REK688zfj3mx_JNYpZnJeO2vtAvOzuwHllWNxmCdJatFeE8i2rEFh9sRO65BOXnMXMSui3nK5wiTHUy1GXjxHGJg7HAHJvXXzR9GDItsg?purpose=inline)

**Apache Flink**

Designed for stateful stream processing, event-time computation, and low-latency data processing.

[Official project website](https://flink.apache.org/?utm_source=chatgpt.com)

Important concepts:

- Stateful operators.
- Event-time windows.
- Watermarks.
- Checkpointing.
- Savepoints.
- State backends.
- Exactly-once processing guarantees under supported configurations.

### **C. Dask**

[Dask (logiciel)](https://images.openai.com/static-rsc-4/NEqjYUWbvYBKE_vbQqVcRiJrIqkXt0Jhgk4ABjgiYoADfgtuAq32ZGYKOzYAHsyGvGoPdUMgFx-VwTWPW0HmFdn8Z_7RCnk6xh7j28LEdb2oulp_ype8u9kkdumezGN61E5sO5Kw0tlMvWTXhmfhRiX3zV4KJ7OZcD3WVkLA_t8?purpose=inline)

**Dask**

Extends familiar Python data structures and computation patterns to parallel and distributed execution.

[Official project website](https://www.dask.org/?utm_source=chatgpt.com)

Useful for:

- Larger-than-memory DataFrames.
- Parallel numerical computation.
- Distributed Python workflows.
- Scientific computing.

### **D. Ray**

[Distributed Computing with Ray](https://images.openai.com/static-rsc-4/b5BETvySEUnzW_fLlHm8nVJqETH5BMqNptyK63l6StChRKsAvoP8uB8aZ585EGotlurEHsGLeIO4FIAykJhFVM9e6VOhnSQmVDUhaF53ErXoIg_IATOfK45h9HDNdX_dddQwKnAWxWlribcM31-kUdedHZy1xHbi6lkZSgd_W_A?purpose=inline)

**Ray**

Supports distributed Python applications, reinforcement learning, hyperparameter tuning, and scalable AI workloads.

[Official project website](https://www.ray.io/?utm_source=chatgpt.com)

### **E. Choosing a framework**

Consider:

- Data size.
- Processing complexity.
- Latency.
- Stateful requirements.
- Python compatibility.
- Cluster management.
- Fault tolerance.
- Operational maturity.

A single-machine engine such as DuckDB or Polars may outperform a distributed cluster for smaller workloads because distributed coordination introduces overhead.

Distributed computing should be introduced when workload requirements justify its complexity.

## **09.06 — Stream Processing and Event-Driven Architectures**

Stream processing analyzes data continuously as events arrive.

It is essential when decisions must be made using recent information rather than waiting for scheduled batch jobs.

### **A. Event-driven architecture**

An event represents something that happened.

Examples:

- Transaction authorized.
- Payment reversed.
- Terminal disconnected.
- Energy consumption threshold exceeded.
- Sensor measurement received.
- Merchant configuration changed.

An event-driven system allows producers and consumers to communicate asynchronously.

### **B. Core components**

- Event producer.
- Broker.
- Topic or stream.
- Partition.
- Consumer.
- Consumer group.
- Processing engine.
- State store.
- Dead-letter queue.

### **C. Event processing patterns**

**1. Event notification**

Communicates that something happened.

**2. Event-carried state transfer**

Includes relevant state within the event payload.

**3. Event sourcing**

Stores state changes as an ordered event history from which current state can be reconstructed.

**4. Change Data Capture**

Publishes database changes as events.

These patterns serve different architectural purposes.

### **D. Stream-processing operations**

- Filtering.
- Mapping.
- Aggregation.
- Windowing.
- Joining streams.
- Stateful processing.
- Pattern detection.
- Anomaly detection.

### **E. Windowing**

A window groups events for processing.

Types:

| Window   | Description                           |
| -------- | ------------------------------------- |
| Tumbling | Fixed, non-overlapping intervals      |
| Sliding  | Overlapping intervals                 |
| Session  | Groups events separated by inactivity |
| Global   | Entire stream under a defined trigger |

Example: Calculate transaction volume every minute.

### **F. Delivery semantics**

- At-most-once: Messages may be lost, but are not intentionally redelivered.
- At-least-once: Messages may be delivered more than once.
- Exactly-once: Processing effects are protected against duplicate effects within the guarantees and boundaries of the implementation.

Idempotent consumers are especially important in distributed financial and operational systems.

### **G. Practical applications**

- Real-time fraud detection.
- Payment monitoring.
- IoT analytics.
- Energy optimization.
- Network telemetry.
- Operational alerting.
- Real-time recommendation systems.

## **09.07 — Message Brokers and Event-Stream Platforms**

Message brokers and event-stream platforms provide communication infrastructure between distributed applications.

They reduce direct coupling between producers and consumers.

### **A. Messaging patterns**

**Point-to-point:** One message is consumed by one logical consumer.

**Publish-subscribe:** A message is published to a topic and delivered to multiple subscribers.

**Request-response:** A requester sends a message and expects a response.

**Event streaming:** Events are retained and can be consumed or replayed by independent consumers.

### **B. Major technologies**

[Running Kafka on Production. Apache Kafka is an open-source… | by Pradyumna Khawas | WorkIndia.in | Medium](https://images.openai.com/static-rsc-4/IdgpctULbez35q_RTbMO09b-y6gGSwj0M361O82eRjmf4iacIuOlU2NJe7tJ5nG3ML_-Ramx8HPhw_f2BkJ4-7fTax9B_pG2F5mYYn7fI3Wkxu6lEMjmv6TQdRCI7p2vkYr-RROSNxhp8BCekHH4j-k8olCh620FHns5GrtDyDM?purpose=inline)

**Apache Kafka**

Distributed event storage and streaming, partitions, consumer groups, replay, and event-driven integration.

[Official website](https://kafka.apache.org/?utm_source=chatgpt.com)

[Kurs RabbitMQ | Cztery Tygodnie](https://images.openai.com/static-rsc-4/H_oeDRxHtftZzJbX6HD2c86xJ0HgoIAFw2JVfRoo17gGJ_ZKBJ0Y6sYjdRadkvnUSMLlhqBEDjTAkKE3DLZaq5aoTKOT1Au1eGCktflnXyrMHxV695Klr1GDVUGeoH04TqucmQyJrpuEOURf4Alj33XLqi33JZ8B7_XcB4276oY?purpose=inline)

**RabbitMQ**

Message routing, exchanges, queues, acknowledgements, and flexible messaging patterns.

[Official website](https://www.rabbitmq.com/?utm_source=chatgpt.com)

[Apache Pulsar Logo PNG, SVG, AI Vector – Free Download](https://images.openai.com/static-rsc-4/1yc-rcrVDqrbHpR4Sob1GcHeR0fRL0Xk5N4VeTCa1xrKf8txicPgz3_Sm4I_Zixq_SpXD3bsjI5ZcTC7apaBEFkfzi2AK1TkmIttOT_u4oTRwTeEcTeHT_LTtPbwZ9ADJQRumuXAVFeCTYXkWltCqINuEnspLfMDrk-_YN6VhZc?purpose=inline)

**Apache Pulsar**

Multi-tenant messaging, persistent streams, and distributed storage architecture.

[Official website](https://pulsar.apache.org/?utm_source=chatgpt.com)

[Cedalo - Eclipse Mosquitto MQTT Broker](https://images.openai.com/static-rsc-4/zrgOg0gKB9L-SxmNogRtTKhtLjb6p1cOVwRtbvsQTmZlLK35b3aUwTQ-6gk6R9C8rgfO_RD5_YZpo-hBcAd9tEAYWDLRlqRjpBVcVsVjwMYK9y_0GjMZ8Cfti2SgSYCHHvAeXveOCoOS-e3LqStuPh-zZdRVdinLs-juHhT0SF4?purpose=inline)

**Eclipse Mosquitto**

Lightweight MQTT messaging, particularly useful for IoT and embedded devices.

[Official website](https://mosquitto.org/?utm_source=chatgpt.com)

### **C. Kafka architecture concepts**

- Broker: Server responsible for storing and serving events.
- Topic: Named event stream.
- Partition: Ordered sequence of records within a topic.
- Offset: Record position within a partition.
- Producer: Publishes records.
- Consumer: Reads records.
- Consumer group: Coordinates parallel consumption.
- Replication: Maintains copies across brokers.

Ordering is generally guaranteed within a partition, not automatically across an entire multi-partition topic.

### **D. MQTT concepts**

MQTT is a lightweight publish-subscribe protocol designed for constrained devices and unreliable networks.

Important concepts:

- Broker.
- Publisher.
- Subscriber.
- Topic.
- QoS 0, 1, and 2.
- Retained messages.
- Last Will and Testament.
- Persistent sessions.
- TLS.

MQTT QoS levels describe protocol delivery behavior; they do not independently guarantee exactly-once business processing.

### **E. Selecting a messaging platform**

| Requirement                   | Suitable starting point                 |
| ----------------------------- | --------------------------------------- |
| Durable event streaming       | Kafka or Pulsar                         |
| Complex queue routing         | RabbitMQ                                |
| Lightweight IoT messaging     | MQTT / Mosquitto                        |
| Distributed stream processing | Kafka with Flink or Spark               |
| Request-response RPC          | gRPC or HTTP rather than a broker alone |

## **09.08 — Data Warehouses and Analytical Query Engines**

A data warehouse is designed to support analytical queries across integrated and historical datasets.

Analytical query engines execute those queries efficiently.

### **A. OLTP versus OLAP**

| OLTP                         | OLAP                           |
| ---------------------------- | ------------------------------ |
| Operational transactions     | Analytical queries             |
| Frequent inserts and updates | Large scans and aggregations   |
| Many small operations        | Fewer complex queries          |
| Current operational state    | Historical and aggregated data |
| Transaction integrity        | Analytical throughput          |

Example:

- OLTP: Record a payment authorization.
- OLAP: Analyze monthly transaction success rates across merchants.

### **B. Data warehouse architecture**

Common components:

- Source systems.
- Extraction layer.
- Staging area.
- Transformation layer.
- Fact and dimension tables.
- Semantic layer.
- BI tools.

### **C. Analytical query engines**

[Trino | Databurst Data Engineering Wiki](https://images.openai.com/static-rsc-4/AsZ0MrYjckUBNGcagP0EGk37jkxwTKZnM6crt4TfS2hC-nNvnhlw3BKsL2c4GuYKEOGyCgbP2sriLok6IkuJ28i8LcOyJUQ1OvjT4jDQ_eA1fQhetKcviJL9-n2eEz46q8piabxesW_2RfoyChs3ngw_N4gXrtYRAAxmQnUwPhw?purpose=inline)

**Trino**

Distributed SQL queries across heterogeneous data sources.

[Official website](https://trino.io/?utm_source=chatgpt.com)

[GitHub - duckdb/duckdb: DuckDB is an analytical in-process SQL database management system · GitHub](https://images.openai.com/static-rsc-4/a5tFqfRVaD-BZTPHhsz43jrPrZ3swcFh_N-1ymH9DSFaH_tcrR0eEcP3ct4gRPb5ornmJ0s6Hc1tcyGiTKOUNd_imHrs9IvkqprPZURWWOM2bom-JLJRGFwGClJ2g0kEJ6RDrk1bXaT1MU_0sdyLfEm6ak0M98Kds89V4xHDS70?purpose=inline)

**DuckDB**

In-process analytical database optimized for analytical SQL and columnar workloads.

[Official website](https://duckdb.org/?utm_source=chatgpt.com)

[Search: clickhouse Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/38JH3qULa1TSRr_ZsjBXkR74-waK3pg9GESvuJZuVBjQ2DBqGoyfC7MhkIvH_aE4Fjf8CyUnIOyhP6blOrZmNpbA-44ZD2zhOteb-8Jaek1Em0xHYJVr5DrtXtTvYBRUiwT5aFgqbvU-Chcc93GVss28hbdf_bZqGquIvCfAuf4?purpose=inline)

**ClickHouse**

High-performance analytical database designed for large-scale query workloads.

[Official website](https://clickhouse.com/?utm_source=chatgpt.com)

### **D. Columnar storage**

Traditional row-oriented storage is often efficient for transactional workloads.

Columnar storage groups values by column, improving analytical scans when only a subset of fields is required.

Examples:

- Apache Parquet.
- ORC.
- Column-oriented database storage.

### **E. Query optimization**

Important techniques:

- Predicate pushdown.
- Projection pruning.
- Partition pruning.
- Columnar scans.
- Statistics-based planning.
- Join optimization.
- Materialized views.
- Result caching.
- Parallel execution.

### **F. Analytical workload design**

Consider:

- Query frequency.
- Data volume.
- Concurrent users.
- Scan cost.
- Storage format.
- Partitioning.
- Freshness requirements.
- Query latency.

## **09.09 — Distributed Databases and Storage Systems**

Distributed databases store data across multiple machines while providing mechanisms for access, replication, coordination, and recovery.

They are important for applications that require scalability, availability, and geographically distributed operation.

### **A. Distributed storage concepts**

- Replication.
- Sharding.
- Partitioning.
- Consistent hashing.
- Quorum reads and writes.
- Leader-follower replication.
- Multi-leader replication.
- Conflict resolution.
- Consensus protocols.

### **B. Database categories**

| Category        | Typical use                      |
| --------------- | -------------------------------- |
| Relational      | Transactions and structured data |
| Key-value       | Caching and fast lookups         |
| Document        | Flexible application records     |
| Wide-column     | Distributed high-volume data     |
| Graph           | Relationship-intensive workloads |
| Time-series     | Timestamped measurements         |
| Search engine   | Text search and log analytics    |
| Vector database | Similarity search and embeddings |

### **C. Distributed database technologies**

- PostgreSQL with replication and sharding extensions.
- CockroachDB.
- YugabyteDB.
- Cassandra.
- ScyllaDB.
- MongoDB.
- FoundationDB.
- Redis Cluster.
- Elasticsearch.

### **D. Partitioning and sharding**

Partitioning divides data into smaller units.

Common approaches:

- Range partitioning.
- Hash partitioning.
- List partitioning.
- Time-based partitioning.
- Composite partitioning.

Sharding distributes those partitions across independent storage nodes.

### **E. Replication and quorum**

A quorum is a minimum number of participants required to agree or respond for an operation.

In simplified replicated systems, read and write quorum choices can influence consistency guarantees.

However, quorum formulas alone do not fully describe a database's consistency behavior. Replication protocols, conflict handling, leader election, and failure assumptions also matter.

### **F. Storage-engine considerations**

- Write-ahead logs.
- B-trees.
- Log-structured merge trees.
- Memtables.
- SSTables.
- Compaction.
- Bloom filters.
- Page caching.
- Checkpointing.

These structures affect read/write performance, storage amplification, and recovery behavior.

## **09.10 — Data Lakes, Lakehouses, and Table Formats**

Modern data platforms often separate physical data storage from table management and computation.

This allows analytical systems to operate on large datasets stored in scalable object storage.

### **A. Object storage**

Object storage organizes data as objects within buckets or containers.

Examples:

- Amazon S3.
- Google Cloud Storage.
- Azure Blob Storage.
- MinIO.

It is well suited to large-scale data lakes because it provides scalable storage without requiring traditional filesystem semantics.

### **B. File formats**

| Format  | Characteristics                   |
| ------- | --------------------------------- |
| CSV     | Simple text-based tabular data    |
| JSON    | Flexible semi-structured data     |
| Avro    | Schema-oriented serialization     |
| Parquet | Columnar analytical storage       |
| ORC     | Columnar analytical storage       |
| Arrow   | In-memory columnar representation |

### **C. Table formats**

A table format provides metadata and transaction-management capabilities on top of data files.

Important technologies:

- Apache Iceberg.
- Delta Lake.
- Apache Hudi.

They support capabilities such as:

- Snapshot-based table state.
- Schema evolution.
- Partition evolution.
- Concurrent operations.
- Time travel.
- Transactional metadata management.

### **D. Data lakehouse layers**

A common organization is:

- Bronze: Raw data.
- Silver: Validated and standardized data.
- Gold: Curated analytical datasets.

The layers represent increasing levels of refinement and intended usability.

### **E. Table format comparison**

| Technology | Notable characteristics                                  |
| ---------- | -------------------------------------------------------- |
| Iceberg    | Open table specification, schema and partition evolution |
| Delta Lake | Transactional data-lake capabilities                     |
| Hudi       | Incremental processing and record-level data management  |

Actual feature availability depends on engine and version compatibility.

## **09.11 — Workflow Orchestration and Pipeline Automation**

Data workflows frequently contain many dependent tasks.

Orchestration coordinates their execution, scheduling, retries, monitoring, and recovery.

### **A. Directed Acyclic Graphs**

A workflow is often represented as a DAG.

A DAG contains:

- Nodes representing tasks.
- Directed edges representing dependencies.
- No directed cycles.

Example:

Extract source data

Validate schema

Clean records

Enrich records

Merge and aggregate

Publish analytical dataset

### **B. Orchestration technologies**

[Apache Airflow Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/wmlr9q0CgACz0slILfHbyTZyciJR2tqRqq5fFVle7QJZiey2KXpbWelVUlZlL4llzTMDsghfUJwcHviSDnnayw5_sBbh_6TGNT26ja21hXxwPi0tv6OJaOnIt0fWoscxksMFW32iGnxaw3vrchxIiWJOv24PwikUkPAkvsn9CJE?purpose=inline)

**Apache Airflow**

DAG-based scheduling, monitoring, and execution of workflows.

[Official website](https://airflow.apache.org/?utm_source=chatgpt.com)

[Dagster Brand Kit | Logos, Guidelines & Usage](https://images.openai.com/static-rsc-4/NjBIdNJxjEWX3Udv-AO0XJgSV_PzKudK5efq7BKxFc4SNipkDJxTyJTrrRdKUO6o1N88ywEGG_qPGGIXSh-OH7N9HF5W_-hC9bA4dTs6sKj-wnxn3PSX0NiRXap6kBWdBkenqM63e8Is_JC-WN4YWjRYop7K_-wm0z1Jc7K0KcQ?purpose=inline)

**Dagster**

Asset-oriented orchestration, lineage, and data pipeline development.

[Official website](https://dagster.io/?utm_source=chatgpt.com)

[Brand Assets | Prefect](https://images.openai.com/static-rsc-4/HWfhrwTNfrc9HRI6BHYutZQ_-yDGMiIljLgyfEylWqw6Gg92HXqg2tNavYVKce3i9z1ZUFur4mmns0VqM1tXqcbEi-_6Wy0AKkWNJJpR5blTuxU4KoB25wYLKhNorT0kemtnkjyDsy8vGscThecQS16BG_LiTh32ZclUGI7A2fY?purpose=inline)

**Prefect**

Python-oriented workflow orchestration and execution monitoring.

[Official website](https://www.prefect.io/?utm_source=chatgpt.com)

### **C. Orchestration versus execution**

An important distinction:

- Orchestrator: Decides when and in what order tasks run.
- Processing engine: Performs the actual computation.
- Scheduler: Allocates execution resources.
- Worker: Executes assigned tasks.

Airflow, for example, can orchestrate a Spark job without being the engine that performs its distributed data processing.

### **D. Reliable workflow design**

Use:

- Idempotent tasks.
- Explicit dependencies.
- Retry policies.
- Timeouts.
- Checkpoints.
- Failure notifications.
- Backfills.
- Parameterized runs.
- Versioned workflows.
- Data-quality gates.

### **E. Backfilling**

Backfilling reruns a pipeline for historical periods or missing intervals.

It is useful for:

- Correcting transformation logic.
- Reprocessing late-arriving data.
- Recovering failed workloads.
- Rebuilding analytical datasets.

Backfills must be designed to avoid duplicate or inconsistent outputs.

## **09.12 — Data Infrastructure, Cloud Computing, and Deployment**

Data infrastructure provides the computational resources required to ingest, process, store, and serve data.

Cloud computing makes many of these resources available as managed, scalable services.

### **A. Infrastructure models**

**1. On-premises**

Infrastructure is owned or directly managed by the organization.

**2. Infrastructure as a Service (IaaS)**

Provides virtual machines, storage, and networking.

**3. Platform as a Service (PaaS)**

Provides managed application and data platforms.

**4. Software as a Service (SaaS)**

Provides complete software services.

**5. Serverless**

Abstracts much of the infrastructure management and commonly uses event-driven or usage-based execution models.

### **B. Major cloud platforms**

[롯데마트, 아마존닷컴 사용 'AI 기반 상품추천 서비스' 도입](https://images.openai.com/static-rsc-4/UdiVvcaThQlT7BdcPoYdqyf2qD9XJd0oGXeCijctvz69y-wPDNDUxnYAYheT9aPbSwpvrj3rLQCwhAaPNCFAKeFrdf1BgqrVBXDUi2MP8u8QR9goeXwa41IA3SqK31BjiGwpASYKk-WOIuZDB6iiLG8s721pZZJskk5UbEcB-FY?purpose=inline)

**Amazon Web Services**

[AWS](https://aws.amazon.com/?utm_source=chatgpt.com)

[Google Cloud lancia la "nuvola" XL per caricare petabyte di dati | Wired Italia](https://images.openai.com/static-rsc-4/Facx1VMQFsNTE8TZvvgyPqlX8ThJR7SW8eHgk7Wof5YARrbakOihKY-aziNnMEfb4v_2mVxtLZGhgrk2cAJ91PfHcbDMegie475QARBROZYj1ETP9U4QmKLc6rcRUHflxmRt2O2AYywCcCg_5W75q1HOw9wO6t1GKEM86GqlgrU?purpose=inline)

**Google Cloud**

[Google Cloud](https://cloud.google.com/?utm_source=chatgpt.com)

[Quickstart | v0.24.2 | NannyML Cloud](https://images.openai.com/static-rsc-4/8zeWNOvd8mXIrCixNVvyhzXIwtLbecgZbUW7oSz-LXpKA-1VbwxeXcxPJv2TL7Z7OhYAajyWnQErWy7ZuhvfIqS_u5ZG208km2kptoCilFz45Gzcbdc7EykhvFE8d_GFule4nZdjhed2tv47fdfR2htkd4qgvSA6sL8g0ApJEg0?purpose=inline)

**Microsoft Azure**

[Azure](https://azure.microsoft.com/?utm_source=chatgpt.com)

[Yubi Leverages Oracle Cloud Infrastructure for Enhanced Growth and Profitability](https://images.openai.com/static-rsc-4/bOYO3dtrCfISRZUjj7jUKOyqopxg6MMkb6pFM5nL6AU12fr40xiC3OmRmrREY2UHSU6maUih_TtFXw_5BnPE4ai2HSAkfGeuejq8YY1oy9pEw-qfT0kBTyooQ1QHhLc0Fb-ZJSWW8k8mImOhvkRl_mM-6QnrNSNIkLqqZOjosHI?purpose=inline)

**Oracle Cloud Infrastructure**

[OCI](https://www.oracle.com/cloud/?utm_source=chatgpt.com)

### **C. Common cloud data services**

| Capability             | AWS examples         | Google Cloud examples |
| ---------------------- | -------------------- | --------------------- |
| Object storage         | S3                   | Cloud Storage         |
| Data warehouse         | Redshift             | BigQuery              |
| Streaming              | Kinesis, MSK         | Pub/Sub               |
| Managed Spark          | EMR                  | Dataproc              |
| Serverless compute     | Lambda               | Cloud Run, Functions  |
| Managed databases      | RDS, Aurora          | Cloud SQL, Spanner    |
| Workflow orchestration | Step Functions, MWAA | Workflows, Composer   |

### **D. Containerization**

Containers package applications and dependencies into portable execution environments.

Important technologies:

- Docker.
- Podman.
- containerd.
- Kubernetes.
- Helm.

Containers help standardize deployment across development, testing, and production environments.

### **E. Infrastructure as Code**

Infrastructure as Code defines infrastructure through version-controlled configuration.

Examples:

- Terraform.
- OpenTofu.
- Pulumi.
- AWS CloudFormation.
- Ansible.

Benefits:

- Repeatability.
- Reviewable changes.
- Automated deployment.
- Environment consistency.
- Drift detection.

### **F. Deployment architecture**

Data platforms may use:

- Single-machine deployment.
- Distributed clusters.
- Managed cloud services.
- Hybrid cloud.
- On-premises clusters.
- Kubernetes-based deployment.

Selection depends on data sovereignty, compliance, cost, performance, availability, and operational capability.

## **09.13 — Data Observability, Reliability, and Performance Engineering**

Data observability measures the health and behavior of data systems and pipelines.

Traditional infrastructure monitoring alone cannot establish that data itself is correct, fresh, or complete.

### **A. Data observability dimensions**

1. Freshness: Is data arriving on time?
2. Volume: Is the expected amount of data present?
3. Distribution: Have statistical characteristics changed?
4. Schema: Have fields or types changed unexpectedly?
5. Lineage: Can data movement and dependencies be traced?

### **B. System observability**

Three traditional pillars:

- Metrics.
- Logs.
- Traces.

Useful metrics:

- Pipeline duration.
- Processing throughput.
- Queue depth.
- Consumer lag.
- Failed records.
- CPU and memory.
- Disk utilization.
- Network throughput.
- Data freshness.
- Query latency.

### **C. Reliability engineering**

Important concepts:

**Availability**

\\[ Availability=\frac{Uptime}{Total\ Time} \\]

**Error rate**

\\[ ErrorRate=\frac{Failed\ Operations}{Total\ Operations} \\]

**Throughput**

\\[ Throughput=\frac{Processed\ Records}{Time} \\]

**Latency**

Time required to complete an operation.

### **D. SLI, SLO, and SLA**

- SLI: Service Level Indicator, a measured reliability metric.
- SLO: Service Level Objective, a target for an SLI.
- SLA: Service Level Agreement, a formal commitment with defined consequences.

Example:

An analytical ingestion service may have an SLO requiring 99% of expected data batches to become available within a defined time window.

### **E. Performance engineering**

Important optimization techniques:

- Partition pruning.
- Index optimization.
- Query-plan analysis.
- Parallel processing.
- Resource allocation.
- Memory management.
- Compression.
- Caching.
- Network optimization.
- Data locality.
- Efficient serialization.

### **F. Cost engineering**

Monitor:

- Storage consumption.
- Compute hours.
- Data transfer.
- Query scans.
- Idle resources.
- Replication overhead.
- Retention costs.
- Managed-service charges.

A fast pipeline is not necessarily a cost-efficient pipeline.

## **09.14 — DataOps, Testing, CI/CD, and Infrastructure as Code**

DataOps applies software engineering and operational practices to data pipelines and platforms.

Its objective is to improve data delivery speed, quality, reliability, and maintainability.

### **A. DataOps principles**

- Version control.
- Automated testing.
- Continuous integration.
- Continuous delivery.
- Infrastructure automation.
- Monitoring.
- Collaboration.
- Reproducibility.
- Controlled deployment.

### **B. Data pipeline testing**

| Test category      | Purpose                                  |
| ------------------ | ---------------------------------------- |
| Unit tests         | Validate individual transformation logic |
| Integration tests  | Validate interaction between components  |
| Schema tests       | Validate data structure                  |
| Data-quality tests | Validate constraints and content         |
| Contract tests     | Verify producer-consumer expectations    |
| Regression tests   | Detect unintended behavior changes       |
| Performance tests  | Measure scalability and latency          |
| Recovery tests     | Validate restart and recovery behavior   |

### **C. CI/CD for data engineering**

A typical workflow:

1. Developer modifies pipeline code.
2. Changes are committed to Git.
3. Automated tests execute.
4. Static checks and security scans run.
5. Build artifacts are generated.
6. Changes deploy to a testing environment.
7. Data validation runs.
8. Approved changes deploy to production.
9. Monitoring verifies behavior.

### **D. Environment separation**

Maintain separate environments:

- Development.
- Testing.
- Staging or UAT.
- Production.

Each environment should use appropriate access permissions and data-handling controls.

Production data should not be copied into less-secure environments without appropriate authorization and protection.

### **E. Infrastructure automation**

Infrastructure configuration should be version-controlled and reviewed.

Important practices:

- Reusable modules.
- Remote state protection.
- Secrets management.
- Environment-specific configuration.
- Change plans.
- Policy enforcement.
- Rollback procedures.

### **F. Data pipeline deployment**

A successful deployment must consider both application code and data compatibility.

For example, changing a field from integer to string may require coordinated updates across producers, consumers, warehouse tables, and analytical models.

## **09.15 — Scalable Machine-Learning and Scientific-Computing Infrastructure**

Data engineering infrastructure also supports machine learning, scientific computation, and large-scale AI.

These workloads introduce additional requirements beyond conventional data pipelines.

### **A. Machine-learning infrastructure lifecycle**

1. Data acquisition.
2. Dataset validation.
3. Feature engineering.
4. Experiment execution.
5. Model training.
6. Model evaluation.
7. Model registry.
8. Model deployment.
9. Inference serving.
10. Monitoring and retraining.

### **B. Feature stores**

A feature store manages reusable features for machine-learning training and inference.

It can provide:

- Feature definitions.
- Feature transformations.
- Historical feature retrieval.
- Online feature serving.
- Feature versioning.
- Consistency between training and inference.

An important challenge is preventing training-serving skew.

### **C. Distributed model training**

Large workloads may distribute computation across:

- Multiple CPUs.
- Multiple GPUs.
- Multiple machines.
- Multiple accelerators.

Common strategies:

**Data parallelism:** Different workers process separate data batches while coordinating model updates.

**Model parallelism:** Different parts of a model are distributed across devices.

**Pipeline parallelism:** Different model stages execute across different devices.

**Tensor parallelism:** Operations within large tensor computations are distributed.

### **D. Scientific computing infrastructure**

Scientific workloads may require:

- CPU clusters.
- GPU acceleration.
- High-performance interconnects.
- Distributed memory.
- Parallel numerical solvers.
- Large-scale simulation.
- Reproducible environments.

Important technologies:

- MPI.
- OpenMP.
- CUDA.
- ROCm.
- JAX.
- PyTorch.
- Ray.
- Slurm.
- Kubernetes.

### **E. High-performance computing**

HPC focuses on executing computationally demanding workloads efficiently.

Important concepts:

- FLOPS.
- Memory bandwidth.
- Cache hierarchy.
- Interconnect latency.
- Parallel efficiency.
- Load balancing.
- Communication overhead.
- Strong scaling.
- Weak scaling.

**Strong scaling:** How performance improves as more resources are used for a fixed-size problem.

**Weak scaling:** How performance behaves when problem size increases proportionally with resources.

### **F. Reinforcement-learning infrastructure**

Reinforcement learning often requires repeated interaction between agents and environments.

A typical distributed architecture includes:

- Environment workers.
- Policy workers.
- Experience buffers.
- Learner processes.
- Evaluation workers.
- Experiment tracking.
- Checkpoint storage.

For energy-management research, this could involve parallel simulations of different PV generation profiles, consumption patterns, battery conditions, and control strategies.

## **09.16 — Modern Research: Serverless Data, Real-Time Architectures, Distributed AI, and Next-Generation Data Platforms**

Data infrastructure continues to evolve toward more automated, distributed, intelligent, and real-time systems.

### **A. Serverless data architectures**

Serverless computing abstracts much of the underlying infrastructure management.

Characteristics:

- Event-driven execution.
- Automatic or managed scaling.
- Usage-based pricing.
- Reduced infrastructure administration.
- Managed runtime environments.

Limitations can include cold starts, execution limits, resource constraints, and vendor dependence.

### **B. Real-time data platforms**

Modern applications increasingly require immediate access to current data.

Examples:

- Fraud detection.
- Payment monitoring.
- Smart-grid control.
- IoT anomaly detection.
- Market monitoring.
- Personalized recommendations.

Real-time architecture requires attention to event ordering, late arrivals, state consistency, backpressure, and fault recovery.

### **C. Distributed AI infrastructure**

AI workloads increasingly combine:

- Distributed datasets.
- Model parallelism.
- GPU clusters.
- Distributed inference.
- Vector search.
- Feature stores.
- Retrieval systems.
- Model-serving infrastructure.

### **D. Vector databases and retrieval infrastructure**

Vector databases store numerical representations called embeddings and support similarity search.

Applications:

- Semantic search.
- Retrieval-Augmented Generation (RAG).
- Recommendation systems.
- Image similarity.
- Knowledge retrieval.
- Multimodal search.

Technologies include:

- FAISS.
- Milvus.
- Qdrant.
- Weaviate.
- Chroma.
- pgvector.

Vector similarity is useful but does not replace metadata filtering, authorization, source validation, or conventional database queries.

### **E. Intelligent data platforms**

Emerging capabilities include:

- AI-assisted pipeline generation.
- Automated schema discovery.
- Semantic data catalogs.
- Natural-language analytics.
- Automated anomaly detection.
- Autonomous pipeline recovery.
- Intelligent workload optimization.
- Automated data-quality investigation.

These systems still require human oversight and reliable validation.

### **F. Research frontiers**

| Direction                   | Research focus                                        |
| --------------------------- | ----------------------------------------------------- |
| Serverless analytics        | Simplifying infrastructure management                 |
| Streaming lakehouses        | Unifying real-time and historical data                |
| Distributed AI              | Scaling training and inference                        |
| Data-centric AI             | Improving data quality and representation             |
| Autonomous data engineering | Automated pipeline management                         |
| Confidential computing      | Protecting data during computation                    |
| Federated analytics         | Computing across distributed data ownership           |
| AI-native databases         | Integrating AI capabilities into data engines         |
| Computational storage       | Moving selected computation closer to storage         |
| Neuromorphic computing      | Alternative architectures for specialized computation |

# **Chapter 09 — Integrated Reference Architecture**

The following architecture combines data engineering, distributed computation, streaming, storage, analytics, and machine learning.

**Modern distributed data platform**

**Source systems**

PostgreSQL · APIs · IoT · POS terminals · Application logs · External datasets

**Batch ingestion**

ETL · CDC · Scheduled extraction

**Streaming ingestion**

Kafka · MQTT · Event streams

**Storage infrastructure**

Object storage · PostgreSQL · Data lake · Lakehouse · Time-series storage

**Batch computation**

Spark · DuckDB · SQL

**Stream computation**

Flink · Spark Streaming

**Orchestration and governance**

Airflow · Dagster · DataHub · Quality checks · Lineage · Access control

**Consumers and applications**

Analytics and BI

Machine learning

Scientific research

Real-time decisions

**Platform-wide operations:** CI/CD · Monitoring · Security · Backups · Cost management · Disaster recovery

## **Practical Application — Payment and Energy Data Platforms**

Two examples demonstrate how the same engineering foundations support different domains.

| Component   | Payment analytics             | Energy management                    |
| ----------- | ----------------------------- | ------------------------------------ |
| Sources     | POS, switch, gateway, TMS     | PV, meters, batteries, grid          |
| Acquisition | CDC, APIs, Kafka              | MQTT, APIs, sensors                  |
| Storage     | PostgreSQL, object storage    | Time-series DB, object storage       |
| Processing  | Spark, Flink, SQL             | Python, Spark, stream processors     |
| Analytics   | Approval rate, latency, fraud | Demand, generation, self-consumption |
| ML          | Fraud detection, forecasting  | Load forecasting, RL                 |
| Serving     | Dashboards, APIs, alerts      | Controller, dashboard, optimization  |

The architectural differences emerge from workload requirements, latency, data sensitivity, and control-system constraints.

## **Chapter 09 — Progress**

**Data Engineering and Computational Infrastructure**

# **16 / 16**

Chapter completed

All 16 sections completed.

## **Next — Chapter 10: Exploratory Data Analysis and Visualization**

This chapter covers the process of understanding datasets before formal statistical modeling or machine-learning development.

1. Foundations and philosophy of exploratory data analysis.
2. Data inspection, profiling, and descriptive summaries.
3. Univariate analysis and distribution characterization.
4. Bivariate analysis and relationships between variables.
5. Multivariate analysis and high-dimensional data.
6. Missingness, anomalies, and outlier exploration.
7. Statistical visualization principles and visual perception.
8. Univariate and bivariate visualization techniques.
9. Multivariate visualization and dimensionality reduction.
10. Time-series and temporal visualization.
11. Spatial, geospatial, and network visualization.
12. Interactive dashboards and analytical applications.
13. Visual analytics and human-computer interaction.
14. Statistical graphics, uncertainty, and responsible visualization.
15. Exploratory analysis for machine learning and scientific discovery.
16. Modern research: AI-assisted EDA, automated visualization, and visual analytics at scale.