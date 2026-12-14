# **Volume I — Data Science**

# **Chapter 08 — Data Acquisition, Modeling, and Management**

Data is the fundamental raw material of data science. However, collecting data is only one part of the process. Data must also be represented, validated, cleaned, integrated, modeled, documented, secured, and maintained throughout its lifecycle.

A successful data science system depends not only on algorithms but also on the quality, availability, structure, and governance of its underlying data.

The central question of this chapter is:

**How do we acquire, represent, transform, organize, govern, and maintain data so that it remains reliable and useful for scientific analysis and computational systems?**

## **08.01 — Nature, Classification, and Representation of Data**

Data represents observations, measurements, events, entities, or symbols describing some aspect of reality.

It may originate from physical sensors, human activity, business transactions, scientific experiments, software systems, simulations, or other computational processes.

### **A. Data, information, and knowledge**

These concepts are related but distinct.

- Data: Recorded observations or symbols.
- Information: Data interpreted within a context.
- Knowledge: Understanding derived from information, evidence, and reasoning.
- Insight: A useful interpretation that reveals a pattern, relationship, or opportunity.

Example:

| Level       | Payment-system example                                                              |
| ----------- | ----------------------------------------------------------------------------------- |
| Data        | Transaction response code `00`                                                      |
| Information | The transaction received an approval response                                       |
| Knowledge   | Approval rates differ across certain operating conditions                           |
| Insight     | A particular network condition may be associated with reduced authorization success |

The transformation is not automatic. Context, validation, interpretation, and domain knowledge are essential.

### **B. Major data classifications**

**1. Qualitative data**

Represents categories or characteristics.

Examples:

- Merchant category.
- Transaction status.
- Device model.
- Payment method.
- Clinical diagnosis category.

**2. Quantitative data**

Represents numerical quantities.

Two major types:

- Discrete: Countable values, such as transaction counts.
- Continuous: Values measured over a continuous range, such as voltage or temperature.

**3. Temporal data**

Represents observations associated with time.

Examples:

- Transaction timestamps.
- Energy consumption intervals.
- Sensor measurements.
- Network latency measurements.

**4. Spatial data**

Represents geographic or geometric information.

Examples:

- GPS coordinates.
- Road networks.
- Satellite imagery.
- Geographic boundaries.

**5. Graph data**

Represents entities and relationships.

Examples:

- Social networks.
- Financial transaction networks.
- Computer networks.
- Knowledge graphs.

**6. Multimedia data**

Includes:

- Images.
- Audio.
- Video.
- Medical scans.
- Speech recordings.

### **C. Data representation**

Computers represent information through binary states, but higher-level data structures provide meaningful organization.

Important representations include:

- Binary and hexadecimal.
- Integers and floating-point numbers.
- Strings and character encodings.
- Arrays and tensors.
- Records and objects.
- Tables and relational structures.
- Trees and graphs.
- Time-series sequences.
- Spatial geometries.

### **D. Data encoding**

Encoding converts information into a representation suitable for storage, processing, or transmission.

Examples:

| Encoding         | Purpose                              |
| ---------------- | ------------------------------------ |
| ASCII            | Basic character representation       |
| UTF-8            | Unicode text encoding                |
| UTF-16           | Unicode text encoding                |
| Base64           | Binary-to-text representation        |
| JSON             | Structured data interchange          |
| Protocol Buffers | Compact structured serialization     |
| CBOR             | Compact binary object representation |
| Avro             | Schema-oriented serialization        |

Encoding should not be confused with encryption. Encoding changes representation; encryption protects confidentiality.

## **08.02 — Structured, Semi-Structured, and Unstructured Data**

Data can be classified according to how explicitly its organization is defined.

### **A. Structured data**

Structured data follows a predefined schema, commonly organized into rows and columns.

Example:

| transaction_id | amount | currency | status   |
| -------------- | ------ | -------- | -------- |
| TX001          | 2500   | NPR      | Approved |
| TX002          | 1200   | NPR      | Declined |
| TX003          | 5000   | NPR      | Approved |

Characteristics:

- Clearly defined fields.
- Consistent types.
- Strong schema enforcement.
- Convenient querying and aggregation.

Common technologies:

- PostgreSQL.
- MySQL.
- SQLite.
- SQL Server.
- Oracle Database.

### **B. Semi-structured data**

Semi-structured data has organizational elements but does not necessarily follow a rigid tabular schema.

Examples:

- JSON.
- XML.
- YAML.
- Application logs.
- Email messages.
- Protocol messages.

Example JSON representation:

```
{
  "transaction_id": "TX001",
  "amount": 2500,
  "currency": "NPR",
  "metadata": {
    "terminal_id": "T1001",
    "channel": "POS"
  }
}
```

Common technologies:

- MongoDB.
- Elasticsearch.
- PostgreSQL JSONB.
- Apache Kafka.
- Object storage.

### **C. Unstructured data**

Unstructured data does not have a fixed tabular structure.

Examples:

- Images.
- Audio recordings.
- Video.
- Documents.
- Scanned forms.
- Free-form text.
- Medical imaging.

It often requires specialized processing.

Relevant technologies:

- OpenCV.
- FFmpeg.
- PyTorch.
- TensorFlow.
- OCR systems.
- Speech recognition.
- Vector databases.

### **D. Comparative view**

| Property        | Structured                 | Semi-structured                | Unstructured                  |
| --------------- | -------------------------- | ------------------------------ | ----------------------------- |
| Schema          | Explicit                   | Flexible or embedded           | Often implicit                |
| Querying        | SQL and structured queries | Document/path queries          | Specialized processing        |
| Validation      | Usually straightforward    | Schema-dependent               | Content-dependent             |
| Examples        | Tables                     | JSON, XML                      | Images, audio                 |
| Typical storage | Relational databases       | Document stores, object stores | Object storage, media systems |

### **E. Modern data systems**

Real-world data platforms frequently combine all three forms.

For example, a payment analytics platform might store:

- Transaction records in PostgreSQL.
- Operational events in JSON.
- Terminal logs in object storage.
- Dashboard images and exported reports in file storage.
- Device telemetry in time-series databases.

A modern data architecture must support integration across these formats.

## **08.03 — Data Types, Scales, Schemas, and Data Models**

Data types define the valid representation of individual values. Schemas define the structure of larger datasets. Data models describe how entities and relationships are organized.

### **A. Fundamental data types**

| Type           | Examples                      |
| -------------- | ----------------------------- |
| Boolean        | `true`, `false`               |
| Integer        | `10`, `2500`                  |
| Floating point | `3.14159`                     |
| Decimal        | Exact monetary representation |
| String         | `"Approved"`                  |
| Date           | `2026-12-13`                  |
| Timestamp      | `2026-12-13T10:30:00Z`        |
| Binary         | Images, files, encoded data   |
| Array          | `[1, 2, 3]`                   |
| Object         | Structured key-value data     |
| Null           | Missing or unknown value      |

**Important:** Financial amounts should generally use fixed-precision decimal or integer minor units rather than binary floating-point arithmetic.

For example, NPR 125.50 could be represented as:

- Decimal: `125.50`
- Integer minor units: `12550` paisa

The chosen representation must respect currency precision and transaction rules.

### **B. Data types versus measurement scales**

A numerical value is not automatically suitable for every mathematical operation.

Measurement scales determine what comparisons and calculations are meaningful.

| Scale    | Example            | Meaningful operations  |
| -------- | ------------------ | ---------------------- |
| Nominal  | Payment type       | Equality, frequency    |
| Ordinal  | Risk category      | Ordering               |
| Interval | Temperature °C     | Differences            |
| Ratio    | Transaction amount | Differences and ratios |

### **C. Schema**

A schema describes the structure and constraints of a dataset.

Example:

```
CREATE TABLE transactions (
    transaction_id VARCHAR(64) PRIMARY KEY,
    amount NUMERIC(18, 2) NOT NULL,
    currency CHAR(3) NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL
);
```

A schema can define:

- Field names.
- Data types.
- Required fields.
- Constraints.
- Relationships.
- Default values.
- Indexes.
- Validation rules.

### **D. Schema evolution**

Schemas change as systems evolve.

Common changes include:

- Adding fields.
- Removing deprecated fields.
- Changing field types.
- Renaming attributes.
- Introducing new enumerations.
- Changing nested structures.

Schema compatibility can be:

- Backward compatible.
- Forward compatible.
- Fully compatible.
- Breaking or incompatible.

These distinctions are especially important in event-driven systems and distributed data pipelines.

### **E. Data models**

Three classical levels:

1. Conceptual data model: High-level business entities and relationships.
2. Logical data model: Detailed entities, attributes, and relationships independent of a specific storage implementation.
3. Physical data model: Actual tables, indexes, data types, partitions, and storage structures.

A good data model should reflect both the real-world domain and the operational requirements of the system.

## **08.04 — Data Sources and Acquisition Strategies**

Data acquisition is the process of obtaining data from relevant sources for analysis, processing, or storage.

The acquisition strategy determines how data is accessed, how frequently it is collected, and what quality and governance controls are required.

### **A. Primary data sources**

Primary data is collected directly for the investigation or operational purpose.

Examples:

- Laboratory experiments.
- Sensor measurements.
- Surveys.
- Interviews.
- Controlled observations.
- Application-generated events.

### **B. Secondary data sources**

Secondary data already exists and is reused.

Examples:

- Public datasets.
- Government statistics.
- Scientific publications.
- Historical transaction records.
- Third-party APIs.
- Open research repositories.

### **C. Internal and external data**

| Internal                    | External                |
| --------------------------- | ----------------------- |
| Application databases       | Public APIs             |
| Payment transaction records | Government datasets     |
| Device telemetry            | Weather services        |
| Operational logs            | Research repositories   |
| Customer interactions       | Third-party market data |

### **D. Acquisition strategies**

**1. Batch acquisition**

Data is collected periodically or in predefined batches.

Examples:

- Daily database exports.
- Monthly financial reports.
- Historical energy readings.

**2. Streaming acquisition**

Data is collected continuously or as events occur.

Examples:

- Payment authorization events.
- IoT telemetry.
- Network monitoring.
- Real-time sensor data.

**3. API-based acquisition**

Applications retrieve data through defined interfaces.

Examples:

- REST APIs.
- GraphQL.
- gRPC.
- WebSocket services.

**4. File-based acquisition**

Data is obtained through files such as:

- CSV.
- JSON.
- XML.
- Parquet.
- Avro.
- Excel.
- PDF.

**5. Database extraction**

Data is acquired through database queries, replication, snapshots, or change data capture.

### **E. Acquisition strategy selection**

Consider:

- Data volume.
- Update frequency.
- Latency requirements.
- Source reliability.
- Schema stability.
- Network availability.
- Cost.
- Security.
- Legal permissions.
- Data quality.

The acquisition mechanism should be designed around the intended analytical and operational use.

## **08.05 — Data Collection Methods and Instrumentation**

Data collection is the process of observing, measuring, or recording phenomena.

The quality of subsequent analysis is limited by the quality of the original collection process.

### **A. Major collection methods**

**1. Sensors and instrumentation**

Examples:

- Temperature sensors.
- Voltage and current sensors.
- GPS receivers.
- Accelerometers.
- Smart meters.
- Industrial controllers.

**2. Surveys and questionnaires**

Used to collect structured responses from participants.

Important considerations:

- Question wording.
- Response scales.
- Sampling.
- Non-response.
- Social desirability bias.
- Measurement validity.

**3. Interviews and observations**

Useful for contextual and qualitative data.

**4. Application telemetry**

Applications can generate:

- Request events.
- Performance metrics.
- Error events.
- User interactions.
- Transaction lifecycle events.

**5. Scientific instruments**

Examples include microscopes, spectrometers, medical imaging devices, and laboratory measurement systems.

### **B. Instrument calibration**

Calibration compares an instrument against a known reference to establish measurement accuracy.

Important characteristics:

- Calibration interval.
- Reference standards.
- Measurement range.
- Accuracy.
- Precision.
- Resolution.
- Drift.

### **C. Sampling frequency**

For time-dependent measurements, sampling frequency determines how frequently observations are collected.

For a band-limited signal, the Nyquist–Shannon sampling theorem states that the sampling frequency must exceed twice the highest frequency component to enable ideal reconstruction:

\\[ f_s>2f\_{max} \\]

In practical systems, anti-aliasing filters and additional sampling margin are often required.

### **D. Timestamp quality**

Temporal data collection requires careful timestamp management.

Important issues:

- UTC normalization.
- Time zones.
- Clock synchronization.
- Clock drift.
- Timestamp precision.
- Event time versus processing time.
- Delayed and out-of-order events.

Distributed systems should avoid assuming that local machine clocks are perfectly synchronized.

## **08.06 — APIs, Web Data, Sensors, Logs, and Streaming Acquisition**

Modern data science systems obtain information from heterogeneous sources. These sources often have different formats, protocols, access patterns, and reliability characteristics.

### **A. API-based acquisition**

An API provides a defined interface for accessing data from another system.

Important API styles:

| API technology | Characteristics                     | Common applications      |
| -------------- | ----------------------------------- | ------------------------ |
| REST           | HTTP resources and methods          | Web services             |
| GraphQL        | Client-selected data fields         | Complex application data |
| gRPC           | RPC with Protocol Buffers           | Internal services        |
| WebSocket      | Persistent bidirectional connection | Real-time updates        |
| SOAP           | XML-based messaging                 | Enterprise integration   |
| OData          | Standardized queryable resources    | Enterprise data access   |

Important API concepts:

- Authentication and authorization.
- Pagination.
- Rate limiting.
- Filtering and sorting.
- Versioning.
- Request timeouts.
- Retries and backoff.
- Idempotency.
- Error handling.
- Response validation.

### **B. Web data acquisition**

Web-based acquisition includes collecting information from websites and online resources.

Methods include:

- Public APIs.
- HTML parsing.
- Web crawling.
- Web scraping.
- Structured metadata extraction.
- RSS and Atom feeds.

Common technologies:

- Requests and HTTPX.
- Beautiful Soup.
- Scrapy.
- Playwright.
- Selenium.

Collection must respect applicable access restrictions, terms of service, copyright, privacy, and robots policies. Public accessibility does not automatically imply permission for unrestricted reuse.

### **C. Sensor and IoT acquisition**

IoT devices produce continuous measurements from physical environments.

Typical architecture:

**Physical sensors and devices**

Temperature, voltage, current, energy, location

**Device firmware and edge gateway**

Sampling, filtering, timestamps, buffering

**Communication**

MQTT, HTTP, CoAP, AMQP, DDS

**Ingestion platform**

Validation, routing, buffering, persistence

**Data storage and analytics**

Time-series analysis, visualization, machine learning

### **D. Log acquisition**

Logs capture events generated by applications, operating systems, network services, and infrastructure.

Common log categories:

- Application logs.
- Security logs.
- Audit logs.
- Access logs.
- Database logs.
- Network logs.
- System logs.
- Transaction lifecycle logs.

Structured logging is generally preferable to unstructured free-text logging for automated analysis.

Useful fields include:

- Timestamp.
- Severity.
- Service.
- Environment.
- Event.
- Message.
- Trace ID.
- Request or correlation ID.

Sensitive authentication data, cryptographic keys, PINs, and other protected payment information must not be exposed through logs.

### **E. Streaming acquisition**

Streaming systems process continuously arriving events.

Important concepts:

- Event producer.
- Event consumer.
- Topic.
- Partition.
- Offset.
- Consumer group.
- Event time.
- Processing time.
- Watermark.
- Backpressure.
- Delivery guarantees.

Important technologies:

- Apache Kafka.
- Apache Pulsar.
- Redpanda.
- MQTT brokers such as Mosquitto.
- Apache Flink.
- Spark Structured Streaming.

### **F. Event-time versus processing-time**

- Event time: When the event actually occurred.
- Processing time: When the system processed the event.

This distinction is essential when messages arrive late or out of order.

For example, an energy meter may generate a reading at one time, but an intermittent network connection may deliver it several minutes later.

## **08.07 — Data Ingestion Architectures and Pipelines**

Data ingestion is the process of bringing data from source systems into a data platform.

A data pipeline is a sequence of operations that moves and transforms data from its origin to its destination.

### **A. ETL and ELT**

**ETL — Extract, Transform, Load**

1. Extract data from sources.
2. Transform data into the required structure.
3. Load the processed data into the destination.

**ELT — Extract, Load, Transform**

1. Extract source data.
2. Load it into the destination.
3. Transform it within the destination environment.

| ETL                                    | ELT                                      |
| -------------------------------------- | ---------------------------------------- |
| Transformation before loading          | Transformation after loading             |
| Common in traditional warehouses       | Common in modern cloud platforms         |
| Curated data is loaded                 | Raw data can be retained                 |
| Requires transformation infrastructure | Uses destination processing capabilities |

### **B. Pipeline architecture**

[An Overview of Data Pipeline Architecture](https://images.openai.com/static-rsc-4/AuC7TAXGkS8qvkKuZbFIM68a7tME72O1N0IvBQQnsjOOjUihmvaAzzuHMWeUbGwXcKXcHOEg2R8MAxv4jbS7EmydeAFKY--D_Fy_IwL2tSN83i10DIRMrxhI9lDGJ5notysWnceEyH2ALZvVPOartzuHIJwTbhtdDEmDZYCIPt0?purpose=inline)

[dzone.com](https://dzone.com/articles/an-overview-of-key-components-of-a-data-pipeline?utm_source=chatgpt.com)

A typical pipeline contains:

1. Source systems.
2. Extraction connectors.
3. Ingestion layer.
4. Raw storage.
5. Transformation layer.
6. Data quality validation.
7. Curated storage.
8. Analytics and machine-learning consumers.

### **C. Batch processing**

Batch processing collects and processes data in groups.

Examples:

- Daily settlement reports.
- Historical transaction aggregation.
- Monthly energy consumption analysis.
- Periodic model training.

Advantages:

- Simpler operational model.
- Efficient bulk processing.
- Easier historical reprocessing.

Limitations:

- Processing delay.
- Potentially large workloads.
- Less suitable for immediate decisions.

### **D. Stream processing**

Stream processing handles events continuously or in small time-based windows.

Applications:

- Fraud monitoring.
- Payment-system observability.
- Real-time energy control.
- Network anomaly detection.
- IoT monitoring.

Important concepts:

- Windowing.
- Event-time processing.
- Stateful computation.
- Late-event handling.
- Exactly-once processing semantics.
- Checkpointing.
- Recovery.

### **E. Change Data Capture (CDC)**

CDC identifies changes in a source database and makes them available to downstream systems.

Common approaches:

- Database log-based CDC.
- Trigger-based CDC.
- Query-based polling.
- Timestamp-based extraction.

Technologies include:

- Debezium.
- Kafka Connect.
- Database-native replication.
- Cloud database migration services.

### **F. Pipeline reliability**

Production pipelines should handle:

- Retries.
- Duplicate events.
- Partial failures.
- Dead-letter queues.
- Schema changes.
- Data corruption.
- Recovery and replay.
- Idempotent processing.
- Monitoring and alerting.

**Important distinction:** Exactly-once delivery is not a universal property of distributed messaging systems. End-to-end exactly-once effects require careful coordination between message processing, state management, and destination writes.

### **G. Orchestration**

Workflow orchestration coordinates pipeline execution and dependencies.

Examples:

- Apache Airflow.
- Prefect.
- Dagster.
- Argo Workflows.
- Kubernetes CronJobs.

Orchestration manages scheduling and dependencies; it is not itself the same as data transformation or streaming computation.

## **08.08 — Data Quality Dimensions and Assessment**

Data quality determines whether data is suitable for its intended use.

Poor data quality can produce inaccurate research conclusions, unreliable machine-learning predictions, incorrect financial reporting, and operational failures.

### **A. Major data quality dimensions**

| Dimension    | Meaning                                      | Example                         |
| ------------ | -------------------------------------------- | ------------------------------- |
| Accuracy     | Represents reality correctly                 | Correct transaction amount      |
| Completeness | Required information exists                  | No missing transaction ID       |
| Consistency  | Values agree across systems                  | Matching merchant identifiers   |
| Validity     | Follows defined rules                        | Valid currency code             |
| Uniqueness   | Duplicate records are controlled             | Unique transaction reference    |
| Timeliness   | Available when needed                        | Current sensor readings         |
| Integrity    | Relationships and constraints are maintained | Valid foreign keys              |
| Relevance    | Suitable for intended purpose                | Appropriate research population |

### **B. Data quality rules**

Examples:

- Transaction amount must be non-negative where the transaction type requires it.
- Currency must belong to an accepted currency set.
- Timestamp must follow an accepted format.
- Primary identifiers must be unique.
- Required fields must not be null.
- Foreign-key references must resolve.
- Sensor measurements must respect physically plausible ranges.

Rules should be defined according to business and scientific requirements rather than arbitrary assumptions.

### **C. Data quality profiling**

Profiling examines the characteristics of a dataset.

Common measurements:

- Row count.
- Null percentage.
- Distinct-value count.
- Duplicate count.
- Minimum and maximum.
- Mean and standard deviation.
- Frequency distributions.
- Pattern violations.
- Referential integrity failures.

### **D. Data quality monitoring**

Quality should be measured continuously rather than only during initial ingestion.

Useful approaches:

- Automated validation.
- Schema enforcement.
- Statistical anomaly detection.
- Data contracts.
- Freshness checks.
- Distribution monitoring.
- Pipeline-level quality gates.

### **E. Data quality frameworks and tools**

- Great Expectations.
- Soda.
- Deequ.
- Pandera.
- Pydantic.
- dbt tests.
- Apache Griffin.

### **F. Data contracts**

A data contract defines expectations between data producers and consumers.

It can specify:

- Schema.
- Field definitions.
- Data types.
- Constraints.
- Delivery expectations.
- Ownership.
- Quality thresholds.
- Compatibility requirements.

This is particularly useful in microservices and distributed data architectures.

## **08.09 — Data Cleaning, Preprocessing, and Transformation**

Raw data is rarely ready for direct analysis.

Data preprocessing converts source data into a form suitable for statistical analysis, visualization, machine learning, or operational use.

### **A. Data cleaning**

Typical operations:

- Remove or investigate duplicates.
- Correct inconsistent values.
- Standardize formats.
- Validate types.
- Resolve malformed records.
- Handle missing values.
- Detect suspicious observations.

Cleaning should preserve important information and maintain a record of transformations.

### **B. Data transformation**

Common transformations include:

- Normalization.
- Standardization.
- Aggregation.
- Encoding.
- Binning.
- Parsing.
- Resampling.
- Filtering.
- Feature extraction.

### **C. Normalization**

Min-max normalization maps values to a specified range, commonly \\([0,1]\\):

\\[ x'=\frac{x-x\_{min}}{x\_{max}-x\_{min}} \\]

It is sensitive to extreme values.

### **D. Standardization**

Z-score standardization:

\\[ z=\frac{x-\mu}{\sigma} \\]

This expresses a value in units of standard deviations from the mean.

It is useful for many statistical and machine-learning algorithms.

### **E. Categorical encoding**

Common techniques:

- One-hot encoding.
- Ordinal encoding.
- Binary encoding.
- Frequency encoding.
- Target encoding.
- Learned embeddings.

The encoding method should reflect the meaning of the category.

For example, assigning arbitrary integers to nominal categories may accidentally imply an ordering that does not exist.

### **F. Transformation pipelines**

A preprocessing pipeline should:

1. Fit transformations on training data.
2. Apply learned transformations to validation and test data.
3. Preserve consistent feature definitions.
4. Avoid using future or unavailable information.
5. Track transformation versions.

This prevents data leakage and inconsistent production behavior.

### **G. Feature engineering**

Feature engineering creates useful variables from existing data.

Examples:

- Transaction velocity.
- Rolling energy consumption.
- Time since last event.
- Network error frequency.
- Merchant transaction patterns.
- Battery state-of-charge changes.

Feature engineering is a bridge between data management and machine learning.

## **08.10 — Missing Data, Outliers, and Measurement Errors**

Missing observations, unusual values, and measurement errors can substantially affect statistical analysis and machine-learning performance.

They must be investigated rather than automatically removed.

### **A. Missing data mechanisms**

Three classical categories:

**1. Missing Completely at Random (MCAR)**

Missingness is independent of observed and unobserved data.

**2. Missing at Random (MAR)**

Missingness depends on observed variables but not on the missing value itself, conditional on the observed information.

**3. Missing Not at Random (MNAR)**

Missingness depends on the unobserved value or an unobserved process related to it.

These distinctions affect the suitability of statistical treatments.

### **B. Missing-data handling**

Common techniques:

- Complete-case analysis.
- Mean imputation.
- Median imputation.
- Mode imputation.
- Group-based imputation.
- K-nearest-neighbor imputation.
- Multiple imputation.
- Model-based imputation.
- Explicit missingness indicators.

The appropriate method depends on the missingness mechanism, research objective, and assumptions.

### **C. Outlier detection**

An outlier is an observation that differs substantially from the general pattern.

Methods include:

- Z-score.
- Interquartile range (IQR).
- Modified Z-score.
- Isolation Forest.
- Local Outlier Factor.
- Robust covariance methods.
- Density-based clustering.

IQR method:

\\[ IQR=Q_3-Q_1 \\]

Common exploratory thresholds:

\\[ x\<Q_1-1.5IQR \\]

or

\\[ x>Q_3+1.5IQR \\]

These thresholds identify potential outliers; they do not establish that the observations are erroneous.

### **D. Measurement errors**

Major types:

- Random error.
- Systematic error.
- Calibration error.
- Quantization error.
- Sensor drift.
- Transmission corruption.
- Human recording error.

### **E. Practical considerations**

An unusually large payment may represent fraud, a legitimate high-value transaction, or a data-entry error.

A sudden electricity spike may represent a real appliance load or a sensor fault.

Automatically deleting unusual observations can remove the most scientifically important events.

## **08.11 — Data Integration and Entity Resolution**

Data integration combines information from multiple sources into a coherent representation.

Entity resolution identifies records that refer to the same real-world entity.

### **A. Data integration challenges**

- Different schemas.
- Different identifiers.
- Different data formats.
- Different time zones.
- Duplicate records.
- Conflicting values.
- Inconsistent terminology.
- Different update frequencies.
- Missing relationships.

### **B. Integration strategies**

**1. Schema integration**

Maps different structures into a common representation.

**2. Record linkage**

Identifies records that likely represent the same entity.

**3. Data federation**

Provides a unified access layer over multiple sources without necessarily physically consolidating all data.

**4. Data consolidation**

Copies and combines information into a common storage platform.

### **C. Entity resolution**

Example:

Two systems may contain:

```
Merchant ID: M1001
Merchant Name: ABC Store Pvt. Ltd.
```

and:

```
Merchant Code: 1001
Business Name: ABC Store
```

These records may refer to the same merchant despite differences in identifiers and names.

### **D. Matching techniques**

- Exact matching.
- Rule-based matching.
- Phonetic matching.
- Edit distance.
- Jaro–Winkler similarity.
- Token similarity.
- Probabilistic record linkage.
- Machine-learning classification.

### **E. Graph-based entity resolution**

Relationships can help determine whether records refer to the same entity.

For example:

- Shared address.
- Shared contact information.
- Shared device.
- Related transactions.
- Common organizational ownership.

### **F. Master Data Management (MDM)**

MDM establishes consistent authoritative representations of important business entities.

Typical entities:

- Customers.
- Merchants.
- Products.
- Organizations.
- Devices.
- Accounts.

A master-data system helps reduce inconsistent identity information across applications.

## **08.12 — Data Modeling: Conceptual, Logical, and Physical**

Data modeling defines how information is represented, related, constrained, and stored.

It is essential for designing databases, analytical platforms, operational systems, and machine-learning datasets.

### **A. Conceptual modeling**

Describes important domain entities and relationships.

Example payment-system entities:

- Merchant.
- Terminal.
- Transaction.
- Payment instrument.
- Acquirer.
- Settlement record.

A conceptual model focuses on business meaning rather than database implementation.

### **B. Logical modeling**

Defines detailed entities, attributes, relationships, and constraints.

Example:

**Merchant**

- merchant_id
- merchant_name
- merchant_category
- status

**Terminal**

- terminal_id
- merchant_id
- serial_number
- model
- status

**Transaction**

- transaction_id
- terminal_id
- amount
- currency
- transaction_status
- created_at

Relationships:

- One merchant may have many terminals.
- One terminal may process many transactions.

### **C. Physical modeling**

Defines actual database structures.

Includes:

- Tables.
- Columns.
- Data types.
- Primary keys.
- Foreign keys.
- Indexes.
- Partitions.
- Constraints.
- Storage configuration.

### **D. Relational modeling**

Relational databases represent data through relations, commonly implemented as tables.

Important concepts:

- Relation.
- Tuple.
- Attribute.
- Primary key.
- Foreign key.
- Candidate key.
- Referential integrity.
- Functional dependency.

### **E. Database normalization**

Normalization reduces unnecessary duplication and update anomalies.

Important normal forms:

| Normal form | Main principle                                               |
| ----------- | ------------------------------------------------------------ |
| 1NF         | Atomic attributes and appropriate row structure              |
| 2NF         | No partial dependency on a candidate key                     |
| 3NF         | No inappropriate transitive dependency of non-key attributes |
| BCNF        | Every determinant is a candidate key                         |

Normalization is especially useful in transactional systems.

### **F. Analytical data modeling**

Analytical platforms often use dimensional modeling.

**Star schema:**

- Central fact table.
- Surrounding dimension tables.

Example:

Fact table: `fact_transactions`

Dimensions:

- `dim_date`
- `dim_merchant`
- `dim_terminal`
- `dim_payment_method`
- `dim_location`

Important concepts:

- Fact tables.
- Dimension tables.
- Measures.
- Grain.
- Slowly Changing Dimensions (SCD).
- Surrogate keys.
- Conformed dimensions.

### **G. Data modeling trade-offs**

| Approach              | Strength                                  | Trade-off                             |
| --------------------- | ----------------------------------------- | ------------------------------------- |
| Normalized relational | Strong consistency                        | More joins                            |
| Denormalized          | Faster analytical reads in some workloads | Duplication                           |
| Star schema           | Efficient analytics                       | Requires dimensional design           |
| Document model        | Flexible nested data                      | Relationship management               |
| Graph model           | Relationship traversal                    | Different query and operational model |

## **08.13 — Metadata, Data Catalogs, and Data Dictionaries**

Metadata is data about data.

It describes the structure, meaning, origin, ownership, and management of datasets.

Without metadata, even technically valid datasets can become difficult to understand and reuse.

### **A. Metadata categories**

**1. Structural metadata**

Describes organization and format.

Examples:

- Column names.
- Data types.
- Table relationships.
- File format.
- Schema versions.

**2. Descriptive metadata**

Explains meaning and context.

Examples:

- Dataset title.
- Description.
- Subject area.
- Keywords.
- Business definitions.

**3. Administrative metadata**

Describes management and governance.

Examples:

- Owner.
- Access policy.
- Creation date.
- Retention policy.
- License.
- Classification.

**4. Technical metadata**

Describes implementation.

Examples:

- Storage location.
- Partitioning.
- Compression.
- Encoding.
- Pipeline version.

**5. Operational metadata**

Describes execution and processing.

Examples:

- Last refresh.
- Pipeline status.
- Processing duration.
- Row counts.
- Failure records.

### **B. Data dictionary**

A data dictionary defines fields in a dataset.

Example:

| Field          | Type      | Description                   |
| -------------- | --------- | ----------------------------- |
| transaction_id | String    | Unique transaction identifier |
| amount         | Decimal   | Transaction amount            |
| currency       | String    | ISO currency code             |
| status         | Enum      | Transaction lifecycle status  |
| created_at     | Timestamp | Transaction creation time     |

### **C. Data catalog**

A data catalog provides a searchable inventory of organizational datasets.

It can include:

- Dataset descriptions.
- Technical schemas.
- Ownership.
- Business glossary.
- Lineage.
- Classification.
- Quality metrics.
- Access information.

### **D. Data discovery**

Data discovery helps users locate appropriate datasets.

Useful capabilities:

- Search.
- Filtering.
- Semantic metadata.
- Dataset recommendations.
- Usage statistics.
- Relationship discovery.
- Quality indicators.

### **E. Important technologies**

- DataHub.
- OpenMetadata.
- Apache Atlas.
- Amundsen.
- AWS Glue Data Catalog.
- Microsoft Purview.

Metadata should be maintained as part of the data lifecycle rather than treated as optional documentation.

## **08.14 — Data Provenance, Lineage, and Lifecycle Management**

Data provenance records where data originated and how it was produced.

Data lineage tracks the movement and transformation of data across systems.

Lifecycle management governs data from creation through archival and eventual deletion.

### **A. Provenance**

Important provenance information:

- Original source.
- Collection method.
- Source timestamp.
- Responsible system.
- Transformation history.
- Dataset version.
- Processing environment.
- Research or business purpose.

### **B. Data lineage**

Lineage describes relationships between:

- Source systems.
- Ingestion processes.
- Transformations.
- Tables.
- Reports.
- Features.
- Models.

For example, a model prediction should be traceable to the dataset and feature-processing version used to generate it.

### **C. Model data lineage**

A machine-learning experiment should record:

- Training dataset version.
- Validation dataset version.
- Feature definitions.
- Preprocessing pipeline.
- Model configuration.
- Training code version.
- Evaluation metrics.
- Model artifact.
- Deployment version.

This makes model behavior easier to investigate and audit.

### **D. Data lifecycle**

**1**

**Creation and collection**

Data is generated or acquired.

**2**

**Ingestion**

Data enters the managed environment.

**3**

**Validation and processing**

Quality checks and transformations occur.

**4**

**Storage and use**

Data supports operations, research, and analytics.

**5**

**Archival**

Inactive data is retained according to policy.

**6**

**Deletion or disposal**

Data is securely removed when retention ends.

### **E. Retention and archival**

Retention policies determine how long data remains available.

Consider:

- Legal requirements.
- Business needs.
- Research reproducibility.
- Storage costs.
- Privacy obligations.
- Security classification.
- Regulatory retention periods.

### **F. Data deletion**

Deletion must account for:

- Primary databases.
- Replicas.
- Backups.
- Data warehouses.
- Object storage.
- Derived datasets.
- Cached data.
- Search indexes.

Deletion requirements may be subject to legal retention exceptions and technical constraints.

## **08.15 — Data Governance, Privacy, Security, and Stewardship**

Data governance defines how data is owned, managed, protected, accessed, and used across an organization.

It establishes accountability for data quality, security, compliance, and lifecycle decisions.

### **A. Data governance components**

- Policies.
- Standards.
- Roles and responsibilities.
- Data ownership.
- Data stewardship.
- Quality management.
- Classification.
- Access management.
- Privacy.
- Compliance.
- Auditing.

### **B. Data ownership and stewardship**

**Data owner:** Accountable for a dataset or domain and its appropriate use.

**Data steward:** Responsible for operational data definitions, quality, documentation, and governance practices.

**Data custodian:** Manages technical storage, protection, and access implementation.

These responsibilities may overlap depending on organizational structure.

### **C. Data classification**

A common classification framework:

| Classification | Example                                          |
| -------------- | ------------------------------------------------ |
| Public         | Published research dataset                       |
| Internal       | Internal operational documentation               |
| Confidential   | Business-sensitive records                       |
| Restricted     | Highly sensitive personal or payment information |

Actual classification labels should follow organizational policy.

### **D. Privacy principles**

Important principles include:

- Lawfulness and transparency.
- Purpose limitation.
- Data minimization.
- Accuracy.
- Storage limitation.
- Integrity and confidentiality.
- Accountability.

### **E. Privacy-preserving methods**

- Anonymization.
- Pseudonymization.
- Encryption.
- Access control.
- Differential privacy.
- Federated learning.
- Secure multiparty computation.
- Trusted execution environments.

These methods have different security properties and do not provide interchangeable guarantees.

### **F. Data security**

Important controls:

- Authentication.
- Authorization.
- Least privilege.
- Encryption at rest.
- Encryption in transit.
- Key management.
- Audit logging.
- Backup protection.
- Network segmentation.
- Vulnerability management.
- Secure data disposal.

### **G. Data governance frameworks**

Important references include:

- DAMA-DMBOK.
- ISO/IEC 27001.
- ISO/IEC 27701.
- NIST Privacy Framework.
- NIST Cybersecurity Framework.
- COBIT.
- Applicable national privacy and data-protection laws.

A framework provides guidance; actual compliance depends on implementation, scope, evidence, and applicable requirements.

### **H. Governance in machine learning**

Machine-learning governance extends beyond raw datasets.

It should also cover:

- Dataset representativeness.
- Label quality.
- Training-data provenance.
- Sensitive attributes.
- Data leakage.
- Bias.
- Model input validation.
- Data drift.
- Model monitoring.
- Dataset and model versioning.

## **08.16 — Modern Data Architectures: Lakehouses, Data Mesh, Data Fabric, and Intelligent Data Management**

Modern organizations operate large, distributed data environments containing transactional, analytical, streaming, and unstructured information.

Traditional centralized data warehouses alone may not satisfy all operational and analytical requirements.

Several architectural approaches have emerged.

### **A. Data warehouse**

A data warehouse is a centralized analytical repository designed for structured, integrated, and query-efficient data.

Characteristics:

- Structured schemas.
- Historical analysis.
- SQL analytics.
- Dimensional modeling.
- Governed datasets.
- Business intelligence.

Examples:

- Snowflake.
- Google BigQuery.
- Amazon Redshift.
- Microsoft Fabric Warehouse.
- PostgreSQL for smaller analytical workloads.

### **B. Data lake**

A data lake stores large volumes of raw or minimally processed data in varied formats.

It commonly uses object storage.

Characteristics:

- Structured, semi-structured, and unstructured data.
- Flexible schema handling.
- Low-cost scalable storage.
- Support for data science and machine learning.
- Separate storage and compute in many implementations.

Examples:

- Amazon S3-based data lakes.
- Azure Data Lake Storage.
- Google Cloud Storage.
- MinIO-based object storage.

### **C. Lakehouse architecture**

A lakehouse combines data-lake storage flexibility with warehouse-like management and analytical capabilities.

Important capabilities:

- ACID transactions.
- Schema enforcement.
- Schema evolution.
- Data versioning.
- Time travel.
- Batch and streaming support.
- Analytical query performance.

Important technologies:

- Delta Lake.
- Apache Iceberg.
- Apache Hudi.
- Parquet.

[FigLab — AI-Powered Scientific Visualization](https://images.openai.com/static-rsc-4/nDBdaklqQuExr2GCXRPf6jzwZDtKhp8ykgZ6oH02ptOkr5Y0Q-vuN0hcOKIlxwc-fFk2rs-UMc6uUFFQ8EzTIxGPskuqbHKUXgmeu7sJ9m9rGIUpM7r-QKpFUgo2zQ8JJr8ppgBXxZdMA4R8M9Bh3dSuRQtuQE01Tb0mym3vIVs?purpose=inline)

[figlab.ai](https://figlab.ai/?utm_source=chatgpt.com)

A common layered approach:

| Layer  | Purpose                                  |
| ------ | ---------------------------------------- |
| Bronze | Raw ingested data                        |
| Silver | Cleaned and standardized data            |
| Gold   | Curated business and analytical datasets |

These names are common conventions, not universal requirements.

### **D. Data mesh**

Data mesh is an organizational and architectural approach to distributed data ownership.

It is based on four major principles:

1. Domain-oriented decentralized ownership.
2. Data as a product.
3. Self-service data infrastructure.
4. Federated computational governance.

Example:

- Payment domain owns payment data products.
- Merchant domain owns merchant data products.
- Risk domain owns fraud-related data products.
- Operations domain owns operational monitoring data products.

Each domain maintains responsibility for data quality and usability.

Data mesh is primarily an operating model and architectural philosophy, not a database technology.

### **E. Data fabric**

Data fabric emphasizes unified data access, integration, metadata, governance, and automation across distributed data environments.

Common capabilities:

- Metadata management.
- Data discovery.
- Data integration.
- Policy enforcement.
- Semantic access.
- Data lineage.
- Automated governance.

Data fabric focuses on connecting and managing heterogeneous data environments.

### **F. Comparative architecture**

| Architecture   | Main focus                  | Core idea                                     |
| -------------- | --------------------------- | --------------------------------------------- |
| Data warehouse | Analytics                   | Centralized structured analytical data        |
| Data lake      | Flexible storage            | Store large volumes of varied data            |
| Lakehouse      | Unified analytical platform | Lake flexibility with stronger management     |
| Data mesh      | Organizational ownership    | Domain-oriented data products                 |
| Data fabric    | Integration and governance  | Unified management across distributed systems |

These architectures are not necessarily mutually exclusive. An organization can use a lakehouse as part of a data mesh and apply data-fabric capabilities for discovery and governance.

### **G. Intelligent data management**

Modern data platforms increasingly incorporate automation and AI.

Applications:

- Automated metadata extraction.
- Schema matching.
- Data-quality anomaly detection.
- Semantic search.
- Automated data classification.
- Entity resolution.
- Data observability.
- Natural-language querying.
- Pipeline optimization.
- AI-assisted data discovery.

However, automated classification and transformation require validation, especially when handling sensitive or regulated information.

### **H. Emerging directions**

- Real-time analytical architectures.
- Streaming lakehouses.
- Vector databases and semantic retrieval.
- Data products and data contracts.
- Knowledge graphs.
- Semantic layers.
- AI-native data platforms.
- Automated data governance.
- Privacy-enhancing technologies.
- Decentralized and federated data systems.

# **Chapter 08 — Practical Reference Architecture**

The following architecture brings together the chapter's concepts into one modern data platform.

**End-to-end data management architecture**

**1. Data sources**

Databases

REST / gRPC APIs

IoT / Sensors

Logs / Files

**2. Acquisition and ingestion**

ETL / ELT · CDC · Kafka · MQTT · API connectors · Batch and streaming

**3. Raw data storage**

Object storage · Data lake · Immutable source records · Bronze layer

**4. Processing and quality**

Cleaning · Transformation · Validation · Entity resolution · Silver layer

**5. Curated data**

Warehouse · Lakehouse · Dimensional models · Gold layer

**6. Data consumers**

BI and reporting

Machine learning

Scientific research

Operational systems

**Cross-cutting capabilities**

Governance

Security

Privacy

Metadata

Lineage

Quality

Monitoring

Access control

Versioning

## **Technology Reference**

| Layer                      | Representative technologies        |
| -------------------------- | ---------------------------------- |
| Programming and processing | Python, Rust, SQL                  |
| Relational storage         | PostgreSQL, MySQL                  |
| NoSQL                      | MongoDB, Redis                     |
| Object storage             | S3, MinIO, GCS                     |
| Streaming                  | Kafka, Pulsar, MQTT                |
| Batch processing           | Spark, DuckDB                      |
| Stream processing          | Flink, Spark Streaming             |
| Transformation             | dbt, SQL, Pandas                   |
| Orchestration              | Airflow, Dagster, Prefect          |
| Table formats              | Iceberg, Delta Lake, Hudi          |
| File formats               | CSV, JSON, Avro, Parquet, ORC      |
| Catalog and governance     | DataHub, OpenMetadata              |
| Quality                    | Great Expectations, Soda           |
| Observability              | Grafana, Prometheus, OpenTelemetry |

## **Chapter 08 — Progress**

**Data Acquisition, Modeling, and Management**

# **16 / 16**

Chapter completed

All 16 sections completed.

## **Next — Chapter 09: Data Engineering and Computational Infrastructure**

This chapter moves from individual datasets and data management into the engineering systems that process, transport, store, and serve data at scale.

It will cover:

1. Foundations and evolution of data engineering.
2. Data engineering lifecycle and architecture.
3. Distributed systems foundations.
4. Batch processing and large-scale computation.
5. Distributed processing frameworks: Hadoop, Spark, and alternatives.
6. Stream processing and event-driven architectures.
7. Message brokers and event-stream platforms.
8. Data warehouses and analytical query engines.
9. Distributed databases and storage systems.
10. Data lakes, lakehouses, and table formats.
11. Workflow orchestration and pipeline automation.
12. Data infrastructure, cloud computing, and deployment.
13. Data observability, reliability, and performance engineering.
14. DataOps, testing, CI/CD, and infrastructure as code.
15. Scalable machine-learning and scientific-computing infrastructure.
16. Modern research: serverless data, real-time architectures, distributed AI, and next-generation data platforms.