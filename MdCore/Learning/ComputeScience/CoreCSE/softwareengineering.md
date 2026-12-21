# 15 · SOFTWARE ENGINEERING

Software Engineering is the systematic application of engineering principles to the specification, design, development, testing, deployment, operation, and evolution of software systems.

It addresses more than writing code. It concerns how software is built reliably, securely, efficiently, collaboratively, and sustainably throughout its lifecycle.

**Core dimensions:**

- Process engineering — how software work is organized.
- Requirements engineering — what the system must do.
- Architecture and design — how the system is structured.
- Development engineering — how software is implemented and maintained.
- Quality engineering — how correctness and quality are established.
- Operations engineering — how software is deployed and operated.
- Project and product management — how value, scope, time, and resources are managed.

```
             SOFTWARE ENGINEERING
                      |
       +--------------+--------------+
       |              |              |
    PROCESS         DESIGN        DEVELOPMENT
       |              |              |
   Requirements   Architecture    Implementation
   Planning       Modeling        Version Control
   Agile          Patterns        Code Review
   Scrum          APIs            Refactoring
   Kanban         DDD             Documentation
       |              |              |
       +--------------+--------------+
                      |
                QUALITY & OPS
                      |
       +--------------+--------------+
       |              |              |
     Testing       Delivery      Operations
     Analysis      CI/CD         Monitoring
     Verification  Automation    Reliability
     Validation    Deployment    Incident Response
```

---

# 15.1 Process Engineering

## 15.1.1 Software Development Life Cycle (SDLC)

**Definition:** A structured process describing the activities required to develop, deliver, operate, and maintain software.

### Core phases

| Phase          | Main activities                   | Deliverables                        |
| -------------- | --------------------------------- | ----------------------------------- |
| Requirements   | Elicit, analyze, prioritize needs | SRS, user stories                   |
| Design         | Architecture, data, interfaces    | Architecture diagrams, design specs |
| Implementation | Coding, integration               | Source code, builds                 |
| Testing        | Verification, validation          | Test cases, reports                 |
| Deployment     | Release and configuration         | Production release                  |
| Maintenance    | Fixes, upgrades, evolution        | Patches, new versions               |

### SDLC activities in practice

**1. Requirements**

- Understand stakeholder needs.
- Identify functional and non-functional requirements.
- Define scope, assumptions, constraints, and acceptance criteria.

**2. Design**

- Select architecture and technology.
- Model data and interfaces.
- Define security, performance, and reliability properties.

**3. Implementation**

- Write code according to standards.
- Apply version control.
- Perform code reviews and static analysis.

**4. Testing**

- Verify components and integrations.
- Validate behavior against user requirements.
- Assess performance, security, and resilience.

**5. Deployment**

- Package and release software.
- Apply configuration and infrastructure changes.
- Monitor rollout and support rollback.

**6. Maintenance**

- Correct defects.
- Adapt to changing environments.
- Improve performance and maintainability.
- Retire unsupported systems safely.

### SDLC models

| Model           | Characteristics                          | Suitable context                     | Limitation                            |
| --------------- | ---------------------------------------- | ------------------------------------ | ------------------------------------- |
| Waterfall       | Sequential phases                        | Stable, well-understood requirements | Expensive changes                     |
| V-model         | Development phases mapped to test levels | Safety-critical and regulated work   | Less flexible                         |
| Iterative       | Repeated refinement                      | Evolving understanding               | Rework may accumulate                 |
| Incremental     | Deliver functionality in portions        | Early value delivery                 | Integration complexity                |
| Spiral          | Risk-driven iterations                   | Large, high-risk projects            | Costly management                     |
| Agile           | Adaptive, feedback-driven                | Changing requirements                | Requires disciplined collaboration    |
| RAD             | Rapid prototyping and development        | UI-heavy business applications       | Less suitable for complex constraints |
| DevOps-oriented | Continuous integration and delivery      | Frequently released systems          | Requires operational maturity         |

### Waterfall model

```
Requirements
     |
     v
   Design
     |
     v
Implementation
     |
     v
  Testing
     |
     v
 Deployment
     |
     v
 Maintenance
```

### V-model

The V-model connects development activities with corresponding verification and validation activities.

```
       Requirements       Acceptance Testing
             \             /
              \           /
        System Design   System Testing
                \       /
                 \     /
          Architecture  Integration Testing
                    \  /
                     \/
                Module Design
                     |
                     v
                  Coding
```

### Important distinction

- **Verification:** Are we building the product correctly?
- **Validation:** Are we building the correct product?

Verification checks conformance to specifications. Validation checks whether the product satisfies actual stakeholder needs.

**Recall:** Lifecycle of software.

---

## 15.1.2 Agile Software Development

**Definition:** An approach to software development based on iterative delivery, collaboration, adaptability, and continuous feedback.

### Agile Manifesto

Four value statements:

1. Individuals and interactions over processes and tools.
2. Working software over comprehensive documentation.
3. Customer collaboration over contract negotiation.
4. Responding to change over following a plan.

The items on the right still have value; Agile emphasizes the items on the left.

### Twelve principles — summarized

1. Satisfy customers through early and continuous delivery.
2. Welcome changing requirements.
3. Deliver working software frequently.
4. Business and developers collaborate daily.
5. Build around motivated individuals.
6. Prefer direct communication.
7. Working software measures progress.
8. Maintain a sustainable development pace.
9. Maintain technical excellence and good design.
10. Practice simplicity.
11. Encourage self-organizing teams.
12. Reflect and continuously improve.

### Agile characteristics

- Short feedback cycles.
- Incremental delivery.
- Frequent prioritization.
- Continuous testing.
- Collaborative planning.
- Adaptive scope.
- Regular retrospectives.

### Agile versus traditional development

| Dimension     | Traditional sequential    | Agile                  |
| ------------- | ------------------------- | ---------------------- |
| Planning      | Mostly upfront            | Continuous             |
| Requirements  | Expected to stabilize     | Expected to evolve     |
| Delivery      | Often one major release   | Frequent increments    |
| Feedback      | At milestones             | Continuous             |
| Change        | Often costly              | Built into the process |
| Documentation | Often phase-oriented      | Maintained as needed   |
| Testing       | May be concentrated later | Integrated throughout  |

Agile does not mean no planning, no documentation, or no architecture. It means planning and documentation evolve with the product.

**Recall:** Iterate, inspect, adapt.

---

## 15.1.3 Scrum

**Definition:** An Agile framework for developing and maintaining products through short, fixed-length iterations called Sprints.

### Scrum accountabilities

| Accountability | Responsibility                                                           |
| -------------- | ------------------------------------------------------------------------ |
| Product Owner  | Maximizes product value and manages Product Backlog                      |
| Scrum Master   | Establishes Scrum effectiveness and removes impediments through coaching |
| Developers     | Create a usable Increment during each Sprint                             |

The Scrum Team is self-managing and cross-functional.

### Scrum artifacts

| Artifact        | Meaning                                   | Commitment         |
| --------------- | ----------------------------------------- | ------------------ |
| Product Backlog | Ordered work needed for the product       | Product Goal       |
| Sprint Backlog  | Sprint Goal, selected work, delivery plan | Sprint Goal        |
| Increment       | Usable, integrated product outcome        | Definition of Done |

### Scrum events

| Event                | Purpose                                             |
| -------------------- | --------------------------------------------------- |
| Sprint               | Fixed-length container, typically one month or less |
| Sprint Planning      | Decide why, what, and how                           |
| Daily Scrum          | Inspect progress and adapt the plan                 |
| Sprint Review        | Inspect the Increment with stakeholders             |
| Sprint Retrospective | Improve team effectiveness and quality              |

### Typical Scrum cycle

```
             Product Backlog
                    |
                    v
              Sprint Planning
                    |
                    v
              Sprint Backlog
                    |
                    v
          +--------------------+
          |   Development      |
          |   Daily Scrum      |
          |   Testing          |
          +--------------------+
                    |
                    v
              Increment
                    |
             +------+------+
             |             |
             v             v
        Sprint Review  Retrospective
             |             |
             +------+------+
                    |
                    v
             Product Backlog
```

### Important Scrum concepts

- **Sprint Goal:** The single objective that gives the Sprint coherence.
- **Definition of Done:** Shared quality criteria an Increment must satisfy.
- **Velocity:** Historical amount of work completed per Sprint, often expressed in story points. It is a planning aid, not a universal productivity measure.
- **Burndown chart:** Remaining work over time.
- **Burnup chart:** Completed work against total scope.

**Recall:** Sprint-based Agile.

---

## 15.1.4 Kanban

**Definition:** A method for managing work by visualizing workflow, limiting work in progress, and improving flow.

### Kanban principles

- Visualize work.
- Limit Work in Progress (WIP).
- Manage flow.
- Make policies explicit.
- Implement feedback loops.
- Improve collaboratively and experimentally.

### Example Kanban board

```
+------------+-------------+-------------+------------+
|   TO DO    | IN PROGRESS |   REVIEW    |    DONE    |
+------------+-------------+-------------+------------+
| Feature A  | Feature B   | Feature C   | Feature D  |
| Feature E  | Bug F       |             | Feature G  |
| Feature H  |             |             | Bug I      |
+------------+-------------+-------------+------------+
                WIP LIMIT: 2
```

### Important metrics

- **Lead time:** Time from request to delivery.
- **Cycle time:** Time from starting work to completing it.
- **Throughput:** Number of completed work items per unit time.
- **Work in Progress:** Items currently being worked on.
- **Flow efficiency:** Proportion of elapsed time spent actively processing work.

Little's Law:

[\
L = \lambda W\
]

Where:

- (L): Average number of items in the system.
- (\lambda): Average throughput.
- (W): Average time an item spends in the system.

Reducing unnecessary WIP often improves predictability and completion time.

### Scrum versus Kanban

| Scrum                           | Kanban                                      |
| ------------------------------- | ------------------------------------------- |
| Fixed-length Sprints            | Continuous flow                             |
| Defined accountabilities        | Flexible roles                              |
| Sprint Backlog                  | Visualized workflow                         |
| Sprint Goal                     | Flow optimization                           |
| Sprint planning                 | Replenishment and continuous prioritization |
| Sprint review and retrospective | Feedback and improvement cadences           |

**Recall:** Flow-based work management.

---

## 15.1.5 DevOps

**Definition:** A cultural and technical approach that integrates software development and IT operations to deliver software continuously and reliably.

### DevOps principles

- Collaboration between development and operations.
- Automation of repetitive processes.
- Continuous feedback.
- Shared responsibility.
- Infrastructure as code.
- Observability and measurement.
- Continuous improvement.

### DevOps lifecycle

```
       PLAN
         |
         v
       CODE
         |
         v
       BUILD
         |
         v
       TEST
         |
         v
      RELEASE
         |
         v
      DEPLOY
         |
         v
      OPERATE
         |
         v
      MONITOR
         |
         +----------> PLAN
```

### Core practices

| Practice                 | Purpose                                                      |
| ------------------------ | ------------------------------------------------------------ |
| CI                       | Integrate changes frequently and verify automatically        |
| Continuous Delivery      | Keep software ready for release                              |
| Continuous Deployment    | Automatically release qualifying changes                     |
| IaC                      | Manage infrastructure through version-controlled definitions |
| Configuration Management | Maintain consistent system configuration                     |
| Observability            | Understand internal system behavior                          |
| Automated Testing        | Detect defects early                                         |
| Blameless Postmortems    | Learn from incidents without personal blame                  |

### DevOps versus SRE versus Platform Engineering

- **DevOps:** Broad culture and practices connecting development and operations.
- **SRE:** Applies software engineering and reliability principles to operations.
- **Platform Engineering:** Builds internal platforms that make reliable development and deployment easier.

**Recall:** Break the development–operations wall.

---

## 15.1.6 Requirements Engineering

**Definition:** The systematic process of discovering, analyzing, documenting, validating, and managing software requirements.

### Requirements engineering lifecycle

```
Stakeholders
     |
     v
Elicitation
     |
     v
Analysis and Negotiation
     |
     v
Specification
     |
     v
Validation
     |
     v
Requirements Management
     |
     +-------> Feedback / Change
```

### Requirement types

**Functional requirements**

Describe what the system must do.

Examples:

- A user can authenticate.
- A payment terminal can submit a transaction.
- A system can generate settlement reports.
- An administrator can disable an account.

**Non-functional requirements**

Describe quality attributes and constraints.

Examples:

- Availability.
- Performance.
- Security.
- Scalability.
- Reliability.
- Maintainability.
- Usability.
- Portability.
- Accessibility.
- Interoperability.

### SMART requirements

Good requirements should be:

- Specific.
- Measurable.
- Achievable.
- Relevant.
- Time-bounded where appropriate.

Example:

Weak: "The API should be fast."

Better: "Under the defined production-like workload, the API should achieve a p95 response time below 300 ms, excluding external dependencies."

### Requirements artifacts

- Software Requirements Specification (SRS).
- User stories.
- Use cases.
- Acceptance criteria.
- Requirements traceability matrix.
- Product backlog.
- Interface specifications.

### User story format

```
As a [user role],
I want [capability],
so that [business value].
```

### Requirements traceability

A traceability matrix connects requirements to design, implementation, and tests.

| Requirement | Design  | Implementation | Test     |
| ----------- | ------- | -------------- | -------- |
| REQ-001     | AUTH-01 | auth_service   | TEST-001 |
| REQ-002     | PAY-01  | payment_api    | TEST-002 |

This is particularly important in safety-critical, financial, and regulated software.

**Recall:** Discover and specify what to build.

---

# 15.2 Architecture and Design

## 15.2.1 System Design

**Definition:** The process of defining a system's components, interfaces, data flows, infrastructure, and operational properties.

### Design objectives

- Scalability.
- Availability.
- Reliability.
- Performance.
- Security.
- Maintainability.
- Fault tolerance.
- Cost efficiency.
- Observability.
- Extensibility.

### Functional and non-functional design

| Functional design     | Non-functional design    |
| --------------------- | ------------------------ |
| Features and behavior | Quality attributes       |
| Use cases             | Performance targets      |
| Business rules        | Availability targets     |
| APIs and workflows    | Security and resilience  |
| Data operations       | Capacity and scalability |

### High-level system design process

1. Clarify requirements and constraints.
2. Estimate traffic, storage, and capacity.
3. Define APIs and data models.
4. Choose architecture and components.
5. Identify failure modes.
6. Design security and consistency.
7. Evaluate cost and operational complexity.
8. Validate with prototypes, models, and load tests.

### Back-of-the-envelope estimation

Useful quantities include:

- Requests per second (RPS).
- Concurrent users.
- Average payload size.
- Daily data growth.
- Storage retention.
- Network bandwidth.
- Cache hit rate.
- Read/write ratio.

Example:

If a system receives 100 requests per second and each request generates 2 KB of stored data:

[\
100 \times 2 \times 86400\
\= 17,280,000 \text{ KB/day}\
]

Approximately 17.3 GB/day using decimal units, before indexes, replication, and storage overhead.

### Common system components

| Component           | Responsibility                           |
| ------------------- | ---------------------------------------- |
| Load balancer       | Distributes incoming traffic             |
| API gateway         | Routes and governs API requests          |
| Cache               | Reduces repeated computation and reads   |
| Database            | Persists structured or unstructured data |
| Message broker      | Decouples asynchronous communication     |
| CDN                 | Delivers content closer to users         |
| Object storage      | Stores files and large objects           |
| Service discovery   | Locates dynamic service instances        |
| Identity provider   | Handles authentication and identity      |
| Observability stack | Collects logs, metrics, and traces       |

### Common design trade-offs

- Consistency versus availability during network partitions.
- Latency versus durability.
- Throughput versus fairness.
- Normalization versus read efficiency.
- Centralization versus operational complexity.
- Synchronous versus asynchronous communication.
- Cost versus redundancy.

**Important:** CAP applies to distributed systems under network partition and uses a consistency notion close to linearizability. It is not the same as ACID consistency, which concerns preserving application invariants.

**Recall:** Design the system, not just the code.

---

## 15.2.2 Software Architecture

**Definition:** The high-level organization of software components, their relationships, constraints, and interactions.

### Architectural styles

#### 1. Layered architecture

Organizes software into layers with distinct responsibilities.

```
+--------------------------+
|    Presentation Layer    |
+--------------------------+
|    Application Layer     |
+--------------------------+
|      Domain Layer        |
+--------------------------+
|   Infrastructure Layer   |
+--------------------------+
|      Data Layer          |
+--------------------------+
```

Advantages:

- Clear separation of concerns.
- Familiar structure.
- Easier organization.

Limitations:

- Layer coupling.
- Potential performance overhead.
- Changes can propagate across layers.

#### 2. Monolithic architecture

The application is deployed as a single unit.

```
+--------------------------------+
|         Application            |
|                                |
| Auth | Payments | Reporting    |
|                                |
| Shared Process and Deployment  |
+--------------------------------+
                 |
              Database
```

Advantages:

- Simple initial deployment.
- Straightforward local development.
- Easier in-process transactions.

Limitations:

- Scaling individual modules is difficult.
- Large codebases can become tightly coupled.
- Deployment risk increases with system size.

A well-modularized monolith can be an excellent architecture.

#### 3. Microservices architecture

A system is divided into independently deployable services.

```
              API Gateway
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
    Auth        Payment     Reporting
   Service      Service      Service
       |           |           |
       v           v           v
    Auth DB     Payment DB  Report DB
```

Advantages:

- Independent deployment.
- Independent scaling.
- Technology flexibility.
- Fault isolation when designed correctly.

Challenges:

- Distributed transactions.
- Network failures.
- Service discovery.
- Observability complexity.
- Data consistency.
- Deployment and security overhead.

Microservices are not automatically more scalable or maintainable than a modular monolith.

#### 4. Hexagonal architecture (Ports and Adapters)

Separates core business logic from external technologies.

```
             External Systems
                    |
              +-----------+
              | Adapters  |
              +-----------+
                    |
                 Ports
                    |
          +-------------------+
          | Application Core  |
          |                   |
          | Domain Logic      |
          +-------------------+
                    |
                 Ports
                    |
              +-----------+
              | Adapters  |
              +-----------+
                    |
          Database / APIs / UI
```

The domain core defines interfaces (ports); external implementations connect through adapters.

#### 5. Clean architecture

Organizes software around business rules, with dependencies pointing inward.

Typical layers:

- Entities.
- Use cases.
- Interface adapters.
- Frameworks and drivers.

The central principle is the dependency rule: inner business policies should not depend on outer infrastructure details.

#### 6. Event-driven architecture

Components communicate through events.

```
Payment Service
      |
      v
  Payment Event
      |
      v
 Message Broker
   /    |     \
  v     v      v
Ledger  Notify  Analytics
Service Service Service
```

Advantages:

- Loose coupling.
- Asynchronous processing.
- Independent consumers.

Challenges:

- Event ordering.
- Duplicate delivery.
- Eventual consistency.
- Schema evolution.
- Debugging distributed workflows.

#### 7. CQRS

Command Query Responsibility Segregation separates write and read models.

```
             Client
               |
          Application API
           /         \
          v           v
      Commands      Queries
          |           |
          v           v
      Write Model  Read Model
          |           ^
          v           |
       Database --> Projection
```

CQRS is useful when read and write requirements differ significantly. It introduces synchronization and consistency complexity.

#### 8. Serverless architecture

Runs application logic through managed execution services, often triggered by requests or events.

Characteristics:

- Managed infrastructure.
- Automatic or elastic scaling.
- Event-driven execution.
- Usage-based pricing.

Challenges:

- Cold starts.
- Execution limits.
- Vendor dependence.
- Distributed debugging.

**Recall:** Architecture determines how components fit together.

---

## 15.2.3 API Design

**Definition:** The process of designing stable, secure, understandable interfaces through which software components communicate.

### Common API styles

| Style               | Characteristics                     | Common use                     |
| ------------------- | ----------------------------------- | ------------------------------ |
| REST                | Resource-oriented HTTP interfaces   | Web and mobile APIs            |
| GraphQL             | Client-selected data fields         | Flexible data retrieval        |
| gRPC                | Protobuf contracts and RPC          | Internal service communication |
| SOAP                | XML-based messaging protocols       | Legacy enterprise integration  |
| WebSocket           | Persistent bidirectional connection | Real-time communication        |
| AsyncAPI/event APIs | Describes asynchronous messages     | Event-driven systems           |

### REST principles

- Resource-oriented URLs.
- Standard HTTP methods.
- Stateless request handling.
- Consistent status codes.
- Appropriate cache behavior.
- Representation through formats such as JSON.

### Common HTTP methods

| Method | Purpose                             |
| ------ | ----------------------------------- |
| GET    | Retrieve resource                   |
| POST   | Create or submit processing request |
| PUT    | Replace resource representation     |
| PATCH  | Partially modify resource           |
| DELETE | Remove resource                     |

### HTTP status code groups

| Group | Meaning           |
| ----- | ----------------- |
| 1xx   | Informational     |
| 2xx   | Successful        |
| 3xx   | Redirection       |
| 4xx   | Client-side error |
| 5xx   | Server-side error |

Examples:

- 200 OK.
- 201 Created.
- 204 No Content.
- 400 Bad Request.
- 401 Unauthorized (authentication required or failed).
- 403 Forbidden.
- 404 Not Found.
- 409 Conflict.
- 422 Unprocessable Content.
- 429 Too Many Requests.
- 500 Internal Server Error.
- 502 Bad Gateway.
- 503 Service Unavailable.
- 504 Gateway Timeout.

### API design best practices

1. Use consistent naming.
2. Validate all inputs.
3. Define request and response schemas.
4. Provide predictable error structures.
5. Support pagination and filtering.
6. Apply authentication and authorization.
7. Use rate limiting.
8. Define timeout and retry behavior.
9. Document APIs using OpenAPI or equivalent.
10. Plan compatibility and versioning.
11. Use idempotency where duplicate requests are possible.
12. Avoid exposing internal implementation details.

### Pagination

**Offset pagination**

```
GET /transactions?limit=50&offset=100
```

Simple, but large offsets can become expensive and concurrent updates may cause inconsistent pages.

**Cursor/keyset pagination**

```
GET /transactions?limit=50&after=transaction_123
```

Uses a stable ordering key. Often more efficient and reliable for large datasets.

### API versioning

Common approaches:

- URL: `/api/v1/transactions`
- Header-based versioning.
- Media-type versioning.

Version only when compatibility requires it. Prefer additive changes and explicit deprecation policies.

### API security

- OAuth 2.0 and OpenID Connect where appropriate.
- Mutual TLS for suitable service-to-service environments.
- Short-lived credentials.
- Least-privilege authorization.
- Input validation.
- Replay protection where necessary.
- Audit logging.
- Secure secret management.

**Recall:** API is the contract between components.

---

## 15.2.4 Design Patterns

**Definition:** Reusable, named approaches to recurring software design problems.

Design patterns describe solutions, not mandatory implementations.

### Creational patterns

| Pattern          | Purpose                                                    |
| ---------------- | ---------------------------------------------------------- |
| Singleton        | Restricts a class to one managed instance                  |
| Factory Method   | Delegates object creation to subclasses or implementations |
| Abstract Factory | Creates related families of objects                        |
| Builder          | Constructs complex objects incrementally                   |
| Prototype        | Creates objects by copying existing instances              |

### Structural patterns

| Pattern   | Purpose                                           |
| --------- | ------------------------------------------------- |
| Adapter   | Makes incompatible interfaces work together       |
| Decorator | Adds behavior without changing the original class |
| Facade    | Provides a simplified interface                   |
| Proxy     | Controls access to another object                 |
| Composite | Treats individual and grouped objects uniformly   |
| Bridge    | Separates abstraction from implementation         |
| Flyweight | Shares state to reduce memory use                 |

### Behavioral patterns

| Pattern                 | Purpose                                               |
| ----------------------- | ----------------------------------------------------- |
| Observer                | Notifies subscribers of state changes                 |
| Strategy                | Encapsulates interchangeable algorithms               |
| Command                 | Represents an operation as an object                  |
| State                   | Changes behavior based on internal state              |
| Iterator                | Traverses collections consistently                    |
| Mediator                | Centralizes communication between components          |
| Chain of Responsibility | Passes requests through handlers                      |
| Template Method         | Defines an algorithm skeleton with customizable steps |
| Visitor                 | Adds operations across object structures              |

### Architectural and enterprise patterns

- Repository.
- Unit of Work.
- Dependency Injection.
- Circuit Breaker.
- Retry with Backoff.
- Bulkhead.
- Saga.
- Outbox.
- Event Sourcing.
- Strangler Fig.
- Anti-Corruption Layer.

### Pattern selection principle

Use a pattern when it reduces complexity or clarifies responsibilities. Unnecessary patterns can create abstraction overhead and make simple software harder to understand.

**Recall:** Reusable design solutions.

---

## 15.2.5 SOLID Principles

SOLID is a group of five object-oriented design principles.

### S — Single Responsibility Principle

A module should have one primary responsibility or one reason to change.

Bad design: One class handles authentication, database access, payment processing, and reporting.

Better design: Separate responsibilities into focused modules.

### O — Open/Closed Principle

Software entities should be open for extension but closed for modification.

New behavior should often be added through abstractions or extension points rather than repeatedly modifying stable code.

### L — Liskov Substitution Principle

Objects of a subtype should be usable wherever the base type is expected without breaking correctness.

A subtype must preserve the behavioral expectations of its abstraction.

### I — Interface Segregation Principle

Clients should not be forced to depend on methods they do not use.

Prefer small, focused interfaces over large interfaces containing unrelated operations.

### D — Dependency Inversion Principle

High-level modules should not depend directly on low-level implementation details. Both should depend on abstractions.

```
       High-Level Policy
              |
              v
          Interface
              ^
              |
       Low-Level Adapter
              |
              v
        External System
```

### SOLID summary

| Principle | Main idea                               |
| --------- | --------------------------------------- |
| SRP       | One responsibility                      |
| OCP       | Extend without unnecessary modification |
| LSP       | Preserve substitutability               |
| ISP       | Small, focused interfaces               |
| DIP       | Depend on abstractions                  |

**Recall:** Design for change and maintainability.

---

## 15.2.6 Domain-Driven Design (DDD)

**Definition:** An approach to software design that centers architecture and modeling around the business domain.

DDD is particularly useful when business rules are complex and terminology matters.

### Strategic DDD

**Ubiquitous Language**

A shared vocabulary used by domain experts, developers, documentation, and code.

**Bounded Context**

A boundary within which a particular domain model and its terminology are consistent.

**Context Map**

Describes relationships and integration boundaries between bounded contexts.

Example:

```
+------------------+       +------------------+
| Merchant Context |------>| Payment Context  |
+------------------+       +------------------+
                                  |
                                  v
                          +------------------+
                          | Settlement       |
                          | Context          |
                          +------------------+
```

A Merchant, Payment, and Settlement domain may use related but distinct models.

### Tactical DDD building blocks

| Concept        | Meaning                                              |
| -------------- | ---------------------------------------------------- |
| Entity         | Object with identity and lifecycle                   |
| Value Object   | Defined by its values, usually immutable             |
| Aggregate      | Cluster of domain objects with consistency boundary  |
| Aggregate Root | Entry point for modifying an aggregate               |
| Repository     | Abstraction for retrieving and persisting aggregates |
| Domain Service | Domain operation not naturally owned by one entity   |
| Domain Event   | Something meaningful that happened in the domain     |
| Factory        | Encapsulates complex object creation                 |

### Strategic versus tactical DDD

- **Strategic:** Domain boundaries, context relationships, business language.
- **Tactical:** Entities, value objects, aggregates, repositories, domain services.

### DDD and microservices

Bounded contexts can inform service boundaries, but one bounded context does not automatically equal one microservice.

**Recall:** Model the business domain.

---

## 15.2.7 UML and Software Modeling

**Unified Modeling Language (UML):** A standardized visual modeling language for describing software structure and behavior.

### Structural diagrams

| Diagram             | Purpose                                     |
| ------------------- | ------------------------------------------- |
| Class               | Classes, attributes, methods, relationships |
| Object              | Object instances and relationships          |
| Component           | Software components and dependencies        |
| Deployment          | Hardware and software deployment topology   |
| Package             | Grouping and dependencies                   |
| Composite Structure | Internal structure and collaboration        |

### Behavioral diagrams

| Diagram       | Purpose                        |
| ------------- | ------------------------------ |
| Use Case      | Actors and system capabilities |
| Activity      | Workflow and process logic     |
| State Machine | State transitions              |
| Sequence      | Time-ordered interactions      |
| Communication | Object interactions and links  |
| Timing        | State/value changes over time  |

### Example: sequence diagram

```
User          API          Payment Service       Database
 |             |                   |                 |
 |-- Request ->|                   |                 |
 |             |-- Process -------->|                 |
 |             |                   |-- Query ------->|
 |             |                   |<-- Result ------|
 |             |<-- Response ------|                 |
 |<-- Result --|                   |                 |
```

### UML relationship types

- Association — structural relationship.
- Aggregation — weak whole-part relationship.
- Composition — strong ownership relationship.
- Generalization — inheritance.
- Dependency — uses or depends on.
- Realization — implements an interface or contract.

### Other modeling notations

- C4 Model — Context, Container, Component, Code.
- BPMN — Business Process Model and Notation.
- ER diagrams — Data relationships.
- SysML — Systems engineering modeling.

**Recall:** Visualize software structure and behavior.

---

# 15.3 Development Engineering

## 15.3.1 Version Control Systems

**Definition:** Systems that record changes to files and enable collaboration, history tracking, branching, and recovery.

### Types

| Type            | Characteristics                        | Examples       |
| --------------- | -------------------------------------- | -------------- |
| Local VCS       | History on one machine                 | RCS            |
| Centralized VCS | Central repository                     | SVN, Perforce  |
| Distributed VCS | Each clone contains repository history | Git, Mercurial |

### Why version control matters

- Change history.
- Collaboration.
- Branching and experimentation.
- Code review.
- Rollback.
- Release management.
- Traceability.
- Auditability.

### Git architecture

```
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository
```

### Git object model

Git stores content using objects:

- Blob — file content.
- Tree — directory structure.
- Commit — snapshot reference, metadata, parent relationship.
- Tag — named reference to a commit.

Git's content-addressed object model uses cryptographic hashes to identify objects.

### Branching

A branch is a movable reference to a commit.

```
A---B---C---D  main
     \
      E---F    feature
```

Branches support independent work and controlled integration.

**Recall:** Track and coordinate code changes.

---

## 15.3.2 Git Commands and Workflows

### Essential commands

| Command           | Purpose                                             |
| ----------------- | --------------------------------------------------- |
| `git init`        | Initialize repository                               |
| `git clone`       | Copy repository                                     |
| `git status`      | Inspect working state                               |
| `git add`         | Stage changes                                       |
| `git commit`      | Create commit                                       |
| `git log`         | Inspect history                                     |
| `git diff`        | Compare changes                                     |
| `git branch`      | Manage branches                                     |
| `git switch`      | Switch branches                                     |
| `git merge`       | Merge histories                                     |
| `git rebase`      | Replay commits on another base                      |
| `git fetch`       | Retrieve remote changes                             |
| `git pull`        | Fetch and integrate changes                         |
| `git push`        | Publish commits                                     |
| `git reset`       | Move references and optionally alter index/worktree |
| `git revert`      | Create a commit that reverses earlier changes       |
| `git stash`       | Temporarily store working changes                   |
| `git cherry-pick` | Apply selected commits                              |

### Reset versus revert versus rebase

| Operation | Effect                                                           | Typical use                 |
| --------- | ---------------------------------------------------------------- | --------------------------- |
| Reset     | Moves a branch reference; mode determines index/worktree effects | Local history correction    |
| Revert    | Creates a new inverse commit                                     | Safely undo shared changes  |
| Rebase    | Replays commits on a new base                                    | Keep feature history linear |

Important reset modes:

- `--soft`: Move HEAD; preserve staged and working changes.
- `--mixed`: Move HEAD; reset staging area, preserve working files.
- `--hard`: Move HEAD and reset staging and working files; can discard work.

Avoid rewriting published shared history unless the team explicitly coordinates it.

### Common workflows

**Git Flow**

- Main.
- Develop.
- Feature branches.
- Release branches.
- Hotfix branches.

**GitHub Flow**

- Main branch.
- Short-lived feature branch.
- Pull request.
- Review and automated checks.
- Merge and deploy.

**Trunk-Based Development**

- Frequent integration into a shared trunk.
- Small changes.
- Short-lived branches or direct commits.
- Feature flags for incomplete functionality.

### Repository hygiene

Common repository files:

| File              | Purpose                               |
| ----------------- | ------------------------------------- |
| `.gitignore`      | Excludes generated and unwanted files |
| `.gitattributes`  | Controls file-specific Git behavior   |
| `.editorconfig`   | Consistent editor formatting          |
| `README.md`       | Project introduction                  |
| `CONTRIBUTING.md` | Contribution workflow                 |
| `CHANGELOG.md`    | Release history                       |
| `CODEOWNERS`      | Review ownership                      |
| `SECURITY.md`     | Security reporting policy             |
| `LICENSE`         | Usage and distribution rights         |

**Recall:** Git records history and supports collaboration.

---

## 15.3.3 Code Review

**Definition:** A systematic examination of proposed code changes by other developers.

### Objectives

- Find defects.
- Improve maintainability.
- Enforce conventions.
- Detect security weaknesses.
- Share knowledge.
- Reduce long-term technical risk.

### Review checklist

1. Does the change meet the requirement?
2. Is the implementation correct?
3. Are edge cases handled?
4. Is input validated?
5. Are errors handled appropriately?
6. Are security assumptions valid?
7. Are tests sufficient?
8. Is the design maintainable?
9. Are database and API changes compatible?
10. Are logs and metrics appropriate?

### Best practices

- Keep pull requests small.
- Explain context and purpose.
- Link requirements or issues.
- Use constructive feedback.
- Distinguish blockers from suggestions.
- Avoid personal criticism.
- Require automated checks.
- Record important architectural decisions.

### Review tools

- GitHub Pull Requests.
- GitLab Merge Requests.
- Gerrit.
- Phabricator-style review systems.

**Recall:** Peer review improves software quality.

---

## 15.3.4 Refactoring

**Definition:** Improving the internal structure of software without changing its externally observable behavior.

### Common techniques

| Technique                             | Purpose                                   |
| ------------------------------------- | ----------------------------------------- |
| Extract Method                        | Move logic into a named function          |
| Rename                                | Improve semantic clarity                  |
| Inline Method                         | Remove unnecessary indirection            |
| Extract Class                         | Separate unrelated responsibilities       |
| Move Method                           | Place behavior with the appropriate owner |
| Replace Conditional with Polymorphism | Reduce complex branching                  |
| Introduce Parameter Object            | Group related parameters                  |
| Encapsulate Field                     | Control access to internal state          |
| Replace Magic Number                  | Use named constants                       |

### Refactoring process

```
Understand Code
      |
      v
Add or Verify Tests
      |
      v
Make Small Change
      |
      v
Run Tests
      |
      v
Review Behavior
      |
      v
Repeat
```

### Refactoring versus rewriting

- Refactoring preserves behavior while improving structure.
- Rewriting replaces substantial implementation.
- Migration moves software to another platform or technology.
- Reengineering changes architecture or implementation more broadly.

Refactoring should be supported by automated tests and controlled changes.

**Recall:** Improve structure without changing behavior.

---

## 15.3.5 Technical Debt

**Definition:** The future cost created by choosing a shortcut, suboptimal design, or incomplete engineering solution.

Technical debt is not always accidental.

### Types

| Type                       | Description                                                    |
| -------------------------- | -------------------------------------------------------------- |
| Intentional and prudent    | Deliberate shortcut with understood consequences               |
| Intentional and reckless   | Shortcut taken without adequate evaluation                     |
| Unintentional and prudent  | Better solution discovered through experience                  |
| Unintentional and reckless | Poor design or implementation caused by inadequate engineering |

### Common sources

- Missing tests.
- Tight coupling.
- Duplicated logic.
- Outdated dependencies.
- Poor documentation.
- Inconsistent data models.
- Fragile deployment processes.
- Temporary workarounds becoming permanent.

### Managing technical debt

1. Identify and document it.
2. Estimate impact and remediation cost.
3. Prioritize by risk and business value.
4. Allocate capacity for repayment.
5. Track improvement over time.

A useful prioritization model considers:

[\
Priority \approx\
\frac{Risk \times Impact \times Frequency}\
{Remediation\ Cost}\
]

This is a heuristic, not a universal formula.

**Recall:** Shortcuts create future engineering costs.

---

## 15.3.6 Software Documentation

**Definition:** Information that explains software behavior, design, use, operation, and maintenance.

### Documentation types

| Type                       | Purpose                                     |
| -------------------------- | ------------------------------------------- |
| README                     | Project overview and getting started        |
| API documentation          | Interface contracts                         |
| Architecture documentation | System structure and constraints            |
| ADR                        | Records architectural decisions             |
| User guide                 | Explains product usage                      |
| Runbook                    | Operational procedures                      |
| Tutorial                   | Teaches a workflow                          |
| Reference                  | Detailed technical specifications           |
| Changelog                  | Records notable changes                     |
| Code comments              | Explains non-obvious implementation details |

### Architecture Decision Records (ADR)

An ADR records:

- Context.
- Decision.
- Alternatives.
- Consequences.
- Status.

Example:

```
ADR-001: Use PostgreSQL for transactional storage

Context:
The application requires relational integrity and transactions.

Decision:
Use PostgreSQL as the primary transactional database.

Alternatives:
Document database, distributed key-value store.

Consequences:
Strong relational capabilities; database operations
and scaling must be managed.
```

### Docs-as-code

Documentation is treated like source code:

- Version-controlled.
- Reviewed.
- Automatically validated.
- Built and published through CI/CD.
- Updated alongside implementation.

### Documentation quality

Good documentation should be:

- Accurate.
- Discoverable.
- Maintained.
- Audience-appropriate.
- Consistent with actual system behavior.

**Recall:** Document for users, developers, and future maintainers.

---

## 15.3.7 Static Analysis

**Definition:** Analysis of software without executing the program.

### Categories

| Technique               | Purpose                                         |
| ----------------------- | ----------------------------------------------- |
| Linting                 | Detect style and common mistakes                |
| Type checking           | Detect incompatible types                       |
| Data-flow analysis      | Track values through a program                  |
| Control-flow analysis   | Examine execution paths                         |
| Taint analysis          | Track untrusted input into sensitive operations |
| Abstract interpretation | Approximate program behavior mathematically     |
| Symbolic execution      | Explore paths using symbolic inputs             |
| Dependency analysis     | Identify vulnerable or problematic libraries    |

### Tools

- ESLint.
- Pylint.
- Ruff.
- mypy.
- Clippy.
- SonarQube.
- Coverity.
- Semgrep.
- CodeQL.

### Static analysis versus dynamic analysis

| Static                              | Dynamic                                     |
| ----------------------------------- | ------------------------------------------- |
| Examines code without execution     | Examines behavior during execution          |
| Can inspect unreachable paths       | Requires executed paths                     |
| Finds some classes of defects early | Finds runtime-specific problems             |
| May produce false positives         | Depends on test inputs and runtime coverage |

**Recall:** Analyze without running.

---

## 15.3.8 Formal Specification and Methods

**Definition:** Mathematical techniques for precisely describing software behavior and verifying properties.

### Core concepts

**Specification:** Defines permitted behavior and system constraints.

**Invariant:** A property that must remain true.

**Precondition:** What must hold before an operation.

**Postcondition:** What must hold after an operation.

**Temporal property:** Describes behavior over time.

### Hoare logic

A Hoare triple:

[\
{P}\ C\ {Q}\
]

Where:

- (P): Precondition.
- (C): Program command.
- (Q): Postcondition.

It expresses that if (P) holds and (C) terminates correctly, then (Q) holds.

### Formal verification approaches

- Model checking.
- Theorem proving.
- Invariant verification.
- Refinement proofs.
- Static verification.
- Contract-based programming.

### Formal specification languages and tools

| Tool/language | Purpose                                     |
| ------------- | ------------------------------------------- |
| TLA+          | Modeling concurrent and distributed systems |
| Alloy         | Relational modeling and constraint analysis |
| Z notation    | Formal specification                        |
| PlusCal       | Algorithmic notation for TLA+               |
| SPIN          | Model checking concurrent systems           |
| Dafny         | Verification-aware programming              |
| Coq           | Interactive theorem proving                 |
| Lean          | Formal proof development                    |

### Where formal methods are valuable

- Cryptographic protocols.
- Distributed consensus.
- Payment and ledger invariants.
- Safety-critical control software.
- Concurrent systems.
- Authentication and authorization logic.

**Recall:** Specify behavior precisely and verify properties.

---

# 15.4 Quality Engineering and Testing

## 15.4.1 Software Testing Fundamentals

**Definition:** The process of evaluating software to discover defects and determine whether it satisfies specified requirements.

### Verification versus validation

- Verification: Does implementation conform to specification?
- Validation: Does the software solve the intended problem?

### Testing levels

| Level       | Scope                           |
| ----------- | ------------------------------- |
| Unit        | Individual functions or modules |
| Integration | Interaction between components  |
| System      | Complete integrated system      |
| Acceptance  | Business and user requirements  |

### Test pyramid

```
               /\
              /  \
             / E2E\
            /------\
           /        \
          /Integration\
         /------------\
        /              \
       /   Unit Tests   \
      /__________________\
```

A healthy test strategy usually has many fast unit tests, a meaningful integration suite, and a smaller number of end-to-end tests.

### Testing categories

- Functional testing.
- Non-functional testing.
- Regression testing.
- Smoke testing.
- Sanity testing.
- Exploratory testing.
- Compatibility testing.
- Accessibility testing.
- Performance testing.
- Security testing.
- Recovery testing.

### Black-box, white-box, and gray-box testing

| Type      | Knowledge of internals               |
| --------- | ------------------------------------ |
| Black-box | No implementation knowledge required |
| White-box | Internal logic and structure known   |
| Gray-box  | Partial internal knowledge           |

### Test case structure

- Test ID.
- Objective.
- Preconditions.
- Input.
- Steps.
- Expected result.
- Actual result.
- Pass/fail status.

**Recall:** Verify software behavior and quality.

---

## 15.4.2 Unit Testing

**Definition:** Testing the smallest practical units of software independently.

### Principles

- Test one behavior at a time.
- Make tests deterministic.
- Keep tests isolated.
- Use meaningful names.
- Test normal and exceptional cases.
- Avoid dependence on execution order.

### Arrange–Act–Assert

```
Arrange
  |
  v
Act
  |
  v
Assert
```

- Arrange: Prepare state and dependencies.
- Act: Execute the behavior.
- Assert: Check the expected result.

### Test doubles

| Type  | Purpose                            |
| ----- | ---------------------------------- |
| Dummy | Passed but not meaningfully used   |
| Stub  | Supplies predefined responses      |
| Fake  | Simplified working implementation  |
| Mock  | Verifies expected interactions     |
| Spy   | Records calls for later inspection |

### Code coverage

- Statement coverage.
- Branch coverage.
- Function coverage.
- Condition coverage.
- Modified Condition/Decision Coverage (MC/DC).

Coverage measures executed code, not correctness. High coverage does not guarantee high-quality tests.

### Frameworks

- JUnit — Java.
- pytest — Python.
- Jest — JavaScript/TypeScript.
- Vitest — JavaScript/TypeScript.
- Catch2 and GoogleTest — C++.
- Rust's built-in test framework.

**Recall:** Test one unit in isolation.

---

## 15.4.3 Integration Testing

**Definition:** Testing the interactions between two or more components.

### Common integration strategies

**Big Bang**

All components are integrated together and tested as a whole.

- Simple for small systems.
- Difficult fault isolation.

**Top-Down**

Start with high-level components and replace lower dependencies with stubs.

**Bottom-Up**

Start with low-level components and use drivers to test them.

**Sandwich/Hybrid**

Combines top-down and bottom-up strategies.

### Integration test targets

- Database and application.
- REST API and external service.
- Message broker and consumer.
- Authentication provider and application.
- Payment gateway and transaction processor.
- Hardware interface and firmware.

### Important techniques

- Contract testing.
- Test containers.
- Service virtualization.
- API compatibility testing.
- Database migration testing.
- Consumer-driven contract testing.

### Contract testing

Verifies that communicating services obey an agreed interface contract.

It helps detect incompatible changes before deployment.

**Recall:** Test component interactions.

---

## 15.4.4 End-to-End Testing

**Definition:** Testing a complete application workflow from the perspective of a user or external system.

### Example workflow

```
User
 |
 v
Authenticate
 |
 v
Create Transaction
 |
 v
Payment API
 |
 v
Payment Processor
 |
 v
Database / Ledger
 |
 v
Confirmation
```

### Tools

- Selenium.
- Cypress.
- Playwright.
- Appium for mobile applications.

### Best practices

- Test critical business journeys.
- Use controlled test data.
- Avoid unnecessary dependencies on external production systems.
- Use stable selectors.
- Isolate tests where practical.
- Capture logs, screenshots, and traces on failure.
- Keep E2E suites focused.

### Limitations

- Slower execution.
- Higher maintenance cost.
- Greater environmental sensitivity.
- More difficult fault isolation.

**Recall:** Test the complete user journey.

---

## 15.4.5 Property-Based Testing

**Definition:** A testing approach that generates many inputs and verifies general properties rather than checking only manually selected examples.

### Example property

For every valid integer (n):

[\
sort(sort(A)) = sort(A)\
]

Sorting an already sorted collection should produce the same result.

Other properties:

- Encoding followed by decoding restores the original data.
- A transaction total equals the sum of its components.
- Serialization preserves object meaning.
- A valid state transition preserves invariants.

### Concepts

- Generators.
- Shrinking.
- Invariants.
- Preconditions.
- State-machine testing.
- Metamorphic testing.

**Shrinking** reduces a failing input to a smaller example that still reproduces the defect.

### Tools

- QuickCheck.
- Hypothesis.
- fast-check.
- proptest.
- jqwik.

**Recall:** Test properties across generated inputs.

---

## 15.4.6 Fuzz Testing

**Definition:** Automatically supplying varied, malformed, or unexpected inputs to discover crashes, memory errors, hangs, and incorrect behavior.

### Fuzzing approaches

| Approach         | Description                                  |
| ---------------- | -------------------------------------------- |
| Black-box        | Generates inputs without internal knowledge  |
| White-box        | Uses program structure or analysis           |
| Gray-box         | Uses partial feedback such as coverage       |
| Mutation-based   | Modifies existing valid inputs               |
| Generation-based | Generates inputs from a grammar or model     |
| Coverage-guided  | Uses execution coverage to guide exploration |

### Common targets

- Parsers.
- File formats.
- Network protocol implementations.
- Serialization libraries.
- Compilers.
- Cryptographic interfaces.
- Embedded firmware input handlers.

### Tools

- AFL++.
- libFuzzer.
- Honggfuzz.
- OSS-Fuzz.
- Jazzer.
- Atheris.

### Sanitizers

- AddressSanitizer.
- UndefinedBehaviorSanitizer.
- MemorySanitizer.
- ThreadSanitizer.

Fuzzing is especially useful when combined with sanitizers and reproducible test environments.

**Recall:** Explore unexpected inputs automatically.

---

## 15.4.7 CI/CD

**Continuous Integration (CI):** Frequently integrating code changes and automatically validating them.

**Continuous Delivery:** Keeping software in a deployable state, with release approval potentially remaining manual.

**Continuous Deployment:** Automatically deploying qualifying changes to production.

### Typical pipeline

```
Developer Commit
       |
       v
   Build
       |
       v
 Static Analysis
       |
       v
   Unit Tests
       |
       v
Integration Tests
       |
       v
Security Checks
       |
       v
Artifact Creation
       |
       v
 Staging Deploy
       |
       v
Acceptance Checks
       |
       v
 Production Release
       |
       v
 Monitoring
```

### CI/CD pipeline stages

- Source checkout.
- Dependency resolution.
- Build.
- Formatting and linting.
- Static security analysis.
- Unit testing.
- Integration testing.
- Artifact creation.
- Artifact signing.
- Deployment.
- Post-deployment verification.

### Deployment strategies

| Strategy   | Description                                                                               |
| ---------- | ----------------------------------------------------------------------------------------- |
| Recreate   | Replace old version with new version                                                      |
| Rolling    | Gradually replace instances                                                               |
| Blue-Green | Maintain two environments and switch traffic                                              |
| Canary     | Release to a small subset first                                                           |
| Shadow     | Send copied traffic to a new version without using its responses for production decisions |

### Rollback and roll-forward

- Rollback returns to a previous known-good version.
- Roll-forward fixes the issue by deploying a corrected version.

Rollback is not always safe for irreversible database migrations or external side effects.

### Tools

- GitHub Actions.
- GitLab CI/CD.
- Jenkins.
- CircleCI.
- Buildkite.
- Argo CD.
- Tekton.

**Recall:** Automate integration, testing, and delivery.

---

## 15.4.8 Build Systems

**Definition:** Tools and processes that transform source code, dependencies, and configuration into executable artifacts.

### Build stages

```
Source Code
     |
     v
Dependency Resolution
     |
     v
Compilation / Transpilation
     |
     v
Linking / Packaging
     |
     v
Testing
     |
     v
Artifact
```

### Build tools

| Tool   | Common use                           |
| ------ | ------------------------------------ |
| Make   | Dependency-based builds              |
| CMake  | Cross-platform build configuration   |
| Ninja  | Fast build execution                 |
| Bazel  | Large, reproducible builds           |
| Maven  | Java project builds                  |
| Gradle | JVM and Android builds               |
| Cargo  | Rust package and build management    |
| Nix    | Reproducible environments and builds |
| Meson  | Native software build system         |

### Build concepts

- Dependency graph.
- Incremental build.
- Parallel build.
- Cache.
- Artifact.
- Toolchain.
- Cross-compilation.
- Reproducibility.

### Reproducible builds

A reproducible build produces the same output from the same declared inputs and build environment.

Important factors:

- Pinned dependencies.
- Controlled toolchains.
- Deterministic timestamps and ordering.
- Explicit configuration.
- Isolated build environments.
- Recorded provenance.

**Recall:** Automate and standardize software construction.

---

## 15.4.9 Feature Flags

**Definition:** Runtime-controlled switches that enable or disable application behavior without requiring a new deployment.

### Types

- Release flags.
- Experiment flags.
- Operational flags.
- Permission flags.
- Kill switches.

### Example

```
Application
     |
     v
Feature Flag Evaluation
     |
     +------ Enabled ------> New Behavior
     |
     +------ Disabled -----> Existing Behavior
```

### Advantages

- Gradual rollout.
- A/B testing.
- Emergency disabling.
- Environment-specific behavior.
- Decoupling deployment from release.

### Risks

- Flag combinations create complexity.
- Old flags become technical debt.
- Incorrect targeting can expose unintended users.
- Security controls must not rely solely on client-side flags.

### Tools

- Unleash.
- Flagsmith.
- LaunchDarkly.
- OpenFeature-compatible providers.

**Recall:** Control behavior independently of deployment.

---

## 15.4.10 Software Quality Attributes

Quality engineering considers more than whether software works.

### Common quality attributes

| Attribute        | Meaning                                   |
| ---------------- | ----------------------------------------- |
| Correctness      | Meets specified behavior                  |
| Reliability      | Performs correctly over time              |
| Availability     | Remains accessible                        |
| Performance      | Meets latency and throughput requirements |
| Scalability      | Handles increased workload                |
| Security         | Protects systems and data                 |
| Maintainability  | Can be modified safely                    |
| Portability      | Can operate in different environments     |
| Usability        | Is understandable and usable              |
| Interoperability | Works with other systems                  |
| Testability      | Can be tested effectively                 |
| Resilience       | Recovers from faults                      |

### Quality models

- ISO/IEC 25010 — software and system product quality model.
- ISO/IEC/IEEE 12207 — software lifecycle processes.
- ISO/IEC/IEEE 15288 — system lifecycle processes.

### Quality versus process compliance

Following a process does not guarantee quality. Quality must be built into requirements, architecture, implementation, verification, and operations.

**Recall:** Quality is a system property, not just a testing phase.

---

# 15.5 Observability and Operations Engineering

## 15.5.1 Observability

**Definition:** The ability to infer a system's internal state from its external outputs.

### Three pillars

| Pillar  | Description            | Example                 |
| ------- | ---------------------- | ----------------------- |
| Logs    | Discrete events        | Authentication failure  |
| Metrics | Numerical measurements | Requests per second     |
| Traces  | Request execution path | API to database latency |

```
              Application
                   |
        +----------+----------+
        |          |          |
        v          v          v
      Logs      Metrics     Traces
        |          |          |
        v          v          v
     Log Store  Metrics DB  Trace Store
        |          |          |
        +----------+----------+
                   |
                   v
               Dashboards
                   |
                   v
                 Alerts
```

### Structured logging

Prefer machine-readable records with fields such as:

- Timestamp.
- Severity.
- Service.
- Environment.
- Event.
- Message.
- Trace ID.
- Span ID.
- Request ID.

Sensitive data, credentials, payment secrets, and unnecessary personal information should not be logged.

### Metrics types

- Counter.
- Gauge.
- Histogram.
- Summary.

### Distributed tracing

A trace represents a complete logical request. A span represents one operation within that trace.

```
Trace: Request-001
 |
 +-- API Gateway Span
      |
      +-- Auth Span
      |
      +-- Payment Service Span
              |
              +-- Database Span
              |
              +-- External API Span
```

Context propagation connects spans across process boundaries.

### Tools

- OpenTelemetry.
- Prometheus.
- Grafana.
- Jaeger.
- Zipkin.
- Loki.
- Elasticsearch.
- Fluent Bit.
- OpenSearch.

**Recall:** Understand the system from its outputs.

---

## 15.5.2 Monitoring and Alerting

**Definition:** Continuous collection and evaluation of system signals to identify failures, degradation, and abnormal behavior.

### Monitoring categories

- Infrastructure monitoring.
- Application monitoring.
- Database monitoring.
- Network monitoring.
- Security monitoring.
- Business transaction monitoring.
- User experience monitoring.

### Common metrics

- CPU utilization.
- Memory usage.
- Disk I/O.
- Network throughput.
- Request rate.
- Error rate.
- Latency.
- Queue depth.
- Connection pool usage.
- Database query duration.

### The USE method

For resources:

- Utilization.
- Saturation.
- Errors.

### The RED method

For services:

- Rate.
- Errors.
- Duration.

### Alert design principles

- Alert on actionable conditions.
- Avoid excessive notification noise.
- Use meaningful severity levels.
- Include context and runbook links.
- Distinguish symptoms from causes.
- Use escalation policies.

**Recall:** Monitor health and detect degradation.

---

## 15.5.3 Logging

**Definition:** Recording events generated by applications and infrastructure for debugging, auditing, and operational analysis.

### Log levels

| Level | Purpose                                               |
| ----- | ----------------------------------------------------- |
| TRACE | Very detailed execution information                   |
| DEBUG | Diagnostic information                                |
| INFO  | Normal significant events                             |
| WARN  | Unexpected but recoverable condition                  |
| ERROR | Operation failed                                      |
| FATAL | Critical failure that may prevent continued operation |

### Logging best practices

- Use structured logs.
- Include correlation identifiers.
- Use consistent timestamps and time zones.
- Avoid logging secrets.
- Define retention policies.
- Centralize logs where appropriate.
- Control log volume.
- Restrict access to sensitive logs.

### Correlation identifiers

A correlation ID connects related events across components.

For distributed systems, use trace and span identifiers alongside business-level identifiers when appropriate.

**Recall:** Record significant events.

---

## 15.5.4 Tracing

**Definition:** Tracking a logical operation as it moves through multiple components or services.

### Core concepts

- Trace — complete execution path.
- Span — individual operation.
- Parent span — operation that initiated another span.
- Context propagation — carrying trace context between components.
- Sampling — selecting which traces to retain.

### Sampling approaches

- Head-based sampling.
- Tail-based sampling.
- Probability sampling.
- Adaptive sampling.

### Tracing use cases

- Diagnose distributed latency.
- Find slow dependencies.
- Understand service relationships.
- Identify retry storms.
- Locate failure boundaries.

**Recall:** Follow a request across services.

---

## 15.5.5 Site Reliability Engineering (SRE)

**Definition:** Applying software engineering principles to infrastructure and operations to create scalable and reliable services.

### SRE concepts

**Service Level Indicator (SLI)**

A quantitative measurement of service behavior.

Examples:

- Successful request ratio.
- Request latency.
- Data freshness.
- Transaction completion rate.

**Service Level Objective (SLO)**

A target for an SLI over a defined measurement window.

**Service Level Agreement (SLA)**

A formal agreement describing service expectations and possible consequences for failing to meet them.

### Example

- SLI: Percentage of successful valid requests.
- SLO: 99.9% successful requests over a rolling 30-day window.
- SLA: Contractual availability commitment with defined remedies.

### Error budget

If an SLO allows a fraction of requests to fail, the permitted failure amount is the error budget.

For an availability objective of 99.9%:

[\
Error\ Budget = 1 - 0.999 = 0.001\
]

That is 0.1% of the relevant measurement volume or time, depending on the SLI definition.

### SRE practices

- Toil reduction.
- Capacity planning.
- Reliability engineering.
- Automated recovery.
- Incident management.
- SLO-based prioritization.
- Blameless postmortems.

### Toil

Repetitive, manual, operational work that tends to grow with service scale and provides limited lasting engineering value.

**Recall:** Operations through engineering.

---

## 15.5.6 Incident Response

**Definition:** A structured process for detecting, managing, resolving, and learning from operational incidents.

### Incident lifecycle

```
       Detection
           |
           v
         Triage
           |
           v
       Assessment
           |
           v
        Mitigation
           |
           v
        Resolution
           |
           v
        Recovery
           |
           v
       Postmortem
           |
           v
    Preventive Actions
```

### Incident roles

- Incident Commander.
- Technical Lead.
- Operations Lead.
- Communications Lead.
- Subject Matter Experts.
- Scribe or Incident Recorder.

Roles may be combined in small teams.

### Incident severity

Severity should be based on business impact, affected users, data exposure, safety implications, and duration.

### Blameless postmortem

A postmortem should describe:

- What happened.
- Impact.
- Timeline.
- Detection method.
- Root and contributing factors.
- Mitigation.
- Recovery.
- What went well.
- What did not go well.
- Corrective actions and owners.

A blameless culture does not mean absence of accountability. It means investigating system conditions and improving controls rather than defaulting to individual blame.

### Incident versus problem

- Incident: An event that disrupts or degrades service.
- Problem: The underlying cause or recurring condition.
- Change: A modification intended to alter a system.

**Recall:** Detect, mitigate, recover, learn.

---

# 15.6 Advanced Software Architecture and Engineering Practices

## 15.6.1 Scalability and Performance Engineering

**Scalability:** The ability of a system to handle increased workload by adding resources or improving efficiency.

### Vertical scaling

Increase the capacity of one machine.

Advantages:

- Simple operational model.
- No distributed coordination required for the scaling action.

Limitations:

- Hardware limits.
- Potentially expensive.
- Single-machine failure domain.

### Horizontal scaling

Add more machines or service instances.

Advantages:

- Increased capacity.
- Potential redundancy.
- Independent instance scaling.

Limitations:

- Distributed state.
- Coordination.
- Network failures.
- Load balancing.

### Performance concepts

- Latency.
- Throughput.
- Concurrency.
- Queueing.
- Resource utilization.
- Tail latency.
- Backpressure.

### Little's Law

[\
L = \lambda W\
]

For a stable system, average work in progress equals throughput multiplied by average time in the system.

### Tail latency

The latency experienced by slower requests, commonly measured using percentiles:

- p50 — median.
- p90.
- p95.
- p99.
- p99.9.

Average latency alone can conceal serious user-facing performance problems.

### Performance engineering techniques

- Profiling.
- Caching.
- Query optimization.
- Batching.
- Asynchronous processing.
- Connection pooling.
- Load balancing.
- Resource limits.
- Backpressure.
- Capacity testing.

**Recall:** Engineer for workload, not just average usage.

---

## 15.6.2 Resilience Patterns

**Definition:** Design techniques that allow software to continue operating or recover when dependencies and components fail.

### Common patterns

| Pattern              | Purpose                                           |
| -------------------- | ------------------------------------------------- |
| Timeout              | Prevent indefinite waiting                        |
| Retry                | Repeat transiently failed operations              |
| Exponential Backoff  | Increase delay between retries                    |
| Jitter               | Randomize retry timing                            |
| Circuit Breaker      | Stop calls to an unhealthy dependency temporarily |
| Bulkhead             | Isolate resource pools or failure domains         |
| Rate Limiting        | Control request volume                            |
| Load Shedding        | Reject work when overloaded                       |
| Graceful Degradation | Preserve essential features during failure        |
| Health Check         | Report service condition                          |
| Failover             | Switch to a backup component                      |

### Circuit breaker

```
       CLOSED
          |
      Failures
          |
          v
        OPEN
          |
     Wait Period
          |
          v
      HALF-OPEN
       /      \
    Success  Failure
      |         |
      v         v
   CLOSED     OPEN
```

### Retry safety

Retries can produce duplicate effects if an operation is not idempotent.

For state-changing operations, use idempotency keys, unique transaction references, deduplication, or transactional safeguards as appropriate.

**Recall:** Expect failure and design recovery.

---

## 15.6.3 Security Engineering and Secure SDLC

**Definition:** Integrating security requirements, controls, and verification into every phase of software development.

### Secure SDLC

```
Requirements
     |
     v
Threat Modeling
     |
     v
Secure Design
     |
     v
Secure Coding
     |
     v
Security Testing
     |
     v
Secure Deployment
     |
     v
Monitoring and Response
     |
     v
Continuous Improvement
```

### Security practices

- Threat modeling.
- Secure coding standards.
- Input validation.
- Output encoding.
- Authentication and authorization.
- Cryptographic key management.
- Dependency scanning.
- SAST.
- DAST.
- Software Composition Analysis (SCA).
- Secret scanning.
- Container and infrastructure scanning.
- Penetration testing.
- Security logging.
- Vulnerability management.

### Threat modeling

A systematic process to identify:

- Assets.
- Trust boundaries.
- Threat actors.
- Entry points.
- Attack surfaces.
- Abuse cases.
- Security controls.

Common approaches include STRIDE and attack trees.

### Secure design principles

- Least privilege.
- Defense in depth.
- Secure defaults.
- Fail securely.
- Complete mediation.
- Separation of duties.
- Minimize attack surface.
- Avoid security through obscurity.

### DevSecOps

Integrates security into developer workflows and CI/CD pipelines.

Security becomes continuous rather than a final-stage inspection.

**Recall:** Build security into the lifecycle.

---

## 15.6.4 Software Configuration and Environment Management

**Definition:** Managing software settings, dependencies, infrastructure, and deployment environments consistently.

### Typical environments

- Development.
- Testing.
- Integration.
- Staging.
- Production.

### Configuration categories

- Application configuration.
- Database configuration.
- Network configuration.
- Feature flags.
- Secrets.
- Deployment parameters.
- Runtime limits.

### Configuration management principles

- Externalize environment-specific configuration.
- Keep secrets out of source control.
- Use controlled configuration changes.
- Version configuration where appropriate.
- Validate configuration before deployment.
- Detect configuration drift.
- Maintain rollback procedures.

### Infrastructure as Code

Infrastructure is defined and managed through declarative or imperative code.

Examples:

- Terraform.
- OpenTofu.
- Ansible.
- Pulumi.
- CloudFormation.
- Nix.

**Recall:** Make environments repeatable and controlled.

---

# 15.7 Software Project and Product Management

## 15.7.1 Project Management

**Definition:** Planning, organizing, and controlling resources to deliver a defined project outcome.

### Project constraints

The traditional project management triangle:

```
             SCOPE
            /     \
           /       \
          /         \
       TIME ------- COST
```

Changing one constraint can affect the others. Quality and risk must also be managed explicitly.

### Core activities

- Scope definition.
- Estimation.
- Scheduling.
- Resource planning.
- Risk management.
- Stakeholder communication.
- Progress tracking.
- Change management.
- Delivery and closure.

### Estimation techniques

- Expert judgment.
- Analogous estimation.
- Parametric estimation.
- Three-point estimation.
- Planning poker.
- Story points.
- Function points.
- Use-case points.

### Three-point estimation

Using optimistic (O), most likely (M), and pessimistic (P) estimates:

[\
E = \frac{O + 4M + P}{6}\
]

This is the PERT weighted estimate.

### Risk management

A simple risk score can be modeled as:

[\
Risk = Probability \times Impact\
]

Risk management includes:

- Identification.
- Analysis.
- Prioritization.
- Response planning.
- Monitoring.

**Recall:** Manage scope, time, cost, and risk.

---

## 15.7.2 Product Management

**Definition:** Managing the strategy, direction, prioritization, and lifecycle of a product to deliver user and business value.

### Product lifecycle

```
Discovery
    |
    v
Strategy
    |
    v
Roadmap
    |
    v
Development
    |
    v
Launch
    |
    v
Measurement
    |
    v
Improvement
```

### Product concepts

- Product vision.
- Product strategy.
- Roadmap.
- Backlog.
- User research.
- Market analysis.
- Prioritization.
- Product analytics.
- Feedback loops.
- Lifecycle management.

### Prioritization frameworks

- MoSCoW: Must, Should, Could, Won't.
- RICE: Reach, Impact, Confidence, Effort.
- Value versus effort.
- Weighted scoring.
- Cost of delay.

### Product versus project

- Product management focuses on long-term product value and outcomes.
- Project management focuses on delivering a defined scope within constraints.

**Recall:** Build the right product and maximize value.

---

# 15.8 Software Metrics and Engineering Economics

## 15.8.1 Software Metrics

**Definition:** Quantitative measurements used to understand software, engineering processes, quality, and delivery performance.

### Code metrics

- Lines of code.
- Cyclomatic complexity.
- Coupling.
- Cohesion.
- Code duplication.
- Maintainability index.
- Dependency count.

### Process metrics

- Lead time for changes.
- Cycle time.
- Deployment frequency.
- Change failure rate.
- Mean time to restore.
- Defect escape rate.
- Review time.

### DORA metrics

Common software delivery performance measures include:

1. Deployment frequency.
2. Lead time for changes.
3. Change failure rate.
4. Time to restore service.

DORA metrics should be interpreted in context and at the appropriate service or team level, not used as simplistic individual performance scores.

### Metric misuse

Metrics can create harmful incentives when treated as goals without context.

Examples:

- Lines of code as developer productivity.
- Commit count as engineering contribution.
- Story points as team comparison.
- Test coverage as proof of correctness.

**Recall:** Measure outcomes, not activity alone.

---

## 15.8.2 Software Maintenance

**Definition:** Modifying software after delivery to correct, adapt, improve, or prevent problems.

### Maintenance categories

| Type       | Purpose                              |
| ---------- | ------------------------------------ |
| Corrective | Fix defects                          |
| Adaptive   | Adapt to environmental changes       |
| Perfective | Improve functionality or performance |
| Preventive | Reduce future maintenance risk       |

### Maintenance challenges

- Legacy dependencies.
- Knowledge loss.
- Architectural erosion.
- Data migration.
- Compatibility.
- Technical debt.
- Security vulnerabilities.
- Obsolete platforms.

### Legacy modernization approaches

- Rehost.
- Replatform.
- Refactor.
- Rearchitect.
- Rebuild.
- Replace.
- Retire.

**Recall:** Software evolves after release.

---

# 15.9 Software Engineering Standards and Governance

## 15.9.1 Engineering Standards

Standards and frameworks help organizations establish consistent engineering processes and quality expectations.

| Standard/framework | Focus                                                                          |
| ------------------ | ------------------------------------------------------------------------------ |
| ISO/IEC/IEEE 12207 | Software lifecycle processes                                                   |
| ISO/IEC 25010      | Product quality model                                                          |
| ISO/IEC 27001      | Information security management                                                |
| ISO/IEC 27034      | Application security                                                           |
| ISO 9001           | Quality management                                                             |
| IEEE 29148         | Requirements engineering                                                       |
| IEEE 1016          | Software design descriptions                                                   |
| IEEE 829           | Historical software test documentation standard; superseded by newer standards |
| ISO/IEC/IEEE 29119 | Software testing                                                               |
| OWASP SAMM         | Software assurance maturity                                                    |
| NIST SSDF          | Secure software development framework                                          |
| CMMI               | Process and organizational capability improvement                              |

### Governance concepts

- Engineering policies.
- Coding standards.
- Architecture review.
- Change control.
- Release approvals.
- Audit trails.
- Risk management.
- Compliance mapping.
- Evidence collection.

### Regulated software

Financial, healthcare, aviation, industrial, and safety-critical systems may require:

- Requirements traceability.
- Controlled releases.
- Independent verification.
- Secure development evidence.
- Risk analysis.
- Configuration management.
- Formal validation.
- Incident and change records.

**Recall:** Govern engineering quality and compliance.

---

# 15.10 Development Tooling and Ecosystem

## 15.10.1 Integrated Development Environments

**IDE:** Software providing integrated tools for editing, building, debugging, and testing.

Examples:

- Visual Studio.
- Visual Studio Code.
- IntelliJ IDEA.
- PyCharm.
- Eclipse.
- CLion.
- Android Studio.
- Neovim.

### Common capabilities

- Syntax highlighting.
- Code completion.
- Refactoring.
- Debugging.
- Integrated terminals.
- Version control.
- Test integration.
- Static analysis.

## 15.10.2 Debugging

**Definition:** Identifying, analyzing, and correcting defects in software.

### Debugging techniques

- Breakpoints.
- Step over and step into.
- Call stack inspection.
- Variable inspection.
- Watch expressions.
- Core dumps.
- Memory inspection.
- Logging.
- Remote debugging.
- Performance profiling.

### Debugging tools

- GDB.
- LLDB.
- Valgrind.
- perf.
- Visual Studio Debugger.
- Python debugger.
- Browser developer tools.
- Wireshark for network-level diagnosis.

## 15.10.3 Dependency Management

**Definition:** Managing external libraries, packages, versions, and their transitive dependencies.

### Concepts

- Direct dependencies.
- Transitive dependencies.
- Semantic versioning.
- Lockfiles.
- Dependency pinning.
- Vulnerability scanning.
- Package registries.
- Software Bill of Materials (SBOM).

### Semantic versioning

[\
MAJOR.MINOR.PATCH\
]

- Major: Incompatible changes.
- Minor: Backward-compatible functionality.
- Patch: Backward-compatible fixes.

Versioning conventions are not guarantees of compatibility; verify actual project policies.

## 15.10.4 Developer Experience (DevEx)

**Definition:** The overall experience developers have when using an organization's tools, platforms, workflows, documentation, and engineering processes.

Key factors:

- Fast local development.
- Reliable builds.
- Easy testing.
- Clear documentation.
- Good tooling.
- Efficient onboarding.
- Fast feedback.
- Reduced cognitive load.

**Recall:** Good engineering environments improve developer effectiveness.

---

# 15.11 Modern Frontiers and Research

## 15.11.1 Platform Engineering

**Definition:** The discipline of building and maintaining internal developer platforms that provide reusable, supported capabilities to development teams.

### Internal Developer Platform (IDP)

```
             Developer
                 |
                 v
       Developer Portal / CLI
                 |
                 v
       Internal Developer Platform
          /        |         \
         v         v          v
     Templates  CI/CD      Observability
         |         |          |
         v         v          v
      Services  Deployment  Monitoring
```

### Platform capabilities

- Project templates.
- Deployment automation.
- Infrastructure provisioning.
- Secrets integration.
- Observability.
- Policy enforcement.
- Service catalogs.
- Self-service environments.

### Benefits

- Consistency.
- Reduced cognitive load.
- Faster onboarding.
- Reusable engineering capabilities.
- Improved governance.

A platform should be treated as an internal product with developer users and feedback loops.

---

## 15.11.2 GitOps

**Definition:** An operational model in which desired system state is declared in version-controlled repositories and continuously reconciled against actual state.

### GitOps workflow

```
Developer
    |
    v
Git Repository
    |
    v
CI Pipeline
    |
    v
Validated Deployment Config
    |
    v
GitOps Controller
    |
    v
Cluster / Infrastructure
    |
    v
Actual State
    |
    +---- Reconciliation ----+
```

### Principles

- Declarative desired state.
- Version-controlled configuration.
- Automated reconciliation.
- Auditable change history.
- Continuous drift detection.

### Tools

- Argo CD.
- Flux.
- Kubernetes.
- Helm.
- Kustomize.

**Recall:** Git as the source of desired operational state.

---

## 15.11.3 Chaos Engineering

**Definition:** A disciplined approach to experimenting with controlled failures to understand and improve system resilience.

### Experiments

- Service instance termination.
- Network latency injection.
- Dependency unavailability.
- Resource exhaustion.
- Disk pressure.
- Region failure simulation.

### Experiment lifecycle

1. Define steady-state behavior.
2. Form a failure hypothesis.
3. Design a controlled experiment.
4. Limit blast radius.
5. Execute and observe.
6. Compare outcomes.
7. Improve resilience.

### Tools

- Chaos Mesh.
- Litmus.
- Gremlin.
- Toxiproxy.
- Powerful local fault-injection scripts.

Chaos experiments should run in explicitly authorized, controlled environments with safety controls and rollback plans.

**Recall:** Test failure assumptions before real failures occur.

---

## 15.11.4 AI-Assisted Software Engineering

AI tools increasingly support:

- Code generation.
- Code explanation.
- Refactoring.
- Test generation.
- Documentation.
- Debugging.
- Code review assistance.
- Repository search.
- Dependency analysis.
- Vulnerability triage.
- Architecture exploration.

### AI-assisted development workflow

```
Developer Requirement
        |
        v
AI-Assisted Analysis
        |
        v
Implementation Proposal
        |
        v
Human Review
        |
        v
Automated Tests
        |
        v
Security and Quality Checks
        |
        v
Approved Integration
```

### Important risks

- Hallucinated APIs.
- Incorrect assumptions.
- Vulnerable generated code.
- License and provenance concerns.
- Exposure of confidential source code.
- Hidden dependency changes.
- Overreliance on generated tests.
- Weak understanding of system context.

AI-generated code must be reviewed, tested, and validated like any other code.

### AI coding tools and environments

Examples of the evolving ecosystem include:

- GitHub Copilot.
- Cursor.
- Claude Code.
- OpenAI Codex.
- Gemini-based development tools.
- Sourcegraph Cody.
- Continue.
- Aider.

Capabilities and model names change rapidly; evaluate current versions rather than treating any specific model or product as a permanent benchmark.

**Recall:** AI accelerates engineering but does not replace verification.

---

## 15.11.5 Agentic Software Engineering

**Definition:** An approach in which AI agents can plan and execute multi-step software development tasks using tools, repositories, terminals, tests, and other development environments.

### Agentic development loop

```
        Task / Goal
             |
             v
       Planning Agent
             |
             v
      Repository Analysis
             |
             v
      Task Decomposition
             |
             v
      Code Modification
             |
             v
       Tool Execution
             |
             v
       Testing / Review
             |
             v
       Result Evaluation
             |
       +-----+------+
       |            |
     Success      Failure
       |            |
       v            v
    Complete    Replan / Fix
```

### Agent capabilities

- Repository exploration.
- Issue analysis.
- Code modification.
- Test execution.
- Build troubleshooting.
- Documentation updates.
- Pull request preparation.
- Tool orchestration.
- Multi-step task execution.

### Agent architectures

- Single-agent systems.
- Planner–executor systems.
- Multi-agent collaboration.
- Hierarchical agents.
- Tool-using agents.
- Retrieval-augmented development agents.

### Engineering risks

- Destructive repository changes.
- Unintended commands.
- Secret leakage.
- Prompt injection through repository content.
- Incorrect dependency installation.
- Incomplete testing.
- Unreviewed changes.
- Uncontrolled resource usage.

### Safe agentic workflow

- Use isolated workspaces.
- Restrict filesystem and network permissions.
- Protect credentials.
- Require approval for destructive actions.
- Review diffs.
- Run independent tests.
- Preserve audit logs.
- Require human approval for production changes.

Agentic systems should operate under least privilege and explicit tool permissions.

**Recall:** Agents execute workflows; humans retain engineering accountability.

---

## 15.11.6 Autonomous Development Environments

Newer development environments combine AI models, agents, editors, terminals, browser access, and task management.

They aim to support longer development workflows, such as:

- Exploring unfamiliar codebases.
- Planning features.
- Modifying multiple modules.
- Running tests.
- Debugging failures.
- Creating documentation.
- Preparing changes for review.

Products and model integrations evolve rapidly. For example, Google Antigravity is an agent-oriented development environment; specific model availability and session capabilities should be checked against current product documentation rather than assumed from a model name.

### Evaluation criteria

- Task completion rate.
- Correctness.
- Test quality.
- Security.
- Repository awareness.
- Tool reliability.
- Transparency.
- Reproducibility.
- Human oversight.
- Cost and latency.

**Recall:** The IDE is evolving from an editor into an agentic workspace.

---

## 15.11.7 Software Engineering Research Directions

Important research areas include:

- AI-driven program synthesis.
- Automated debugging.
- Learned code representations.
- Automated program repair.
- Neural program analysis.
- Formal verification of generated code.
- Repository-level reasoning.
- Software supply-chain security.
- Self-adaptive systems.
- Autonomous testing.
- Predictive maintenance.
- Human–AI collaboration.
- Energy-efficient software.
- Sustainable computing.
- Quantum software engineering.

A major research challenge is ensuring that automatically generated or modified software is not merely syntactically valid but behaviorally correct, secure, maintainable, and explainable.

---

# 15.12 Practical Laboratories and Project Portfolio

Use local development environments and intentionally isolated test systems. The objective is to understand the engineering process, not merely execute commands.

## Lab 1 — SDLC and Requirements Engineering

**Objective:** Convert an informal problem into a structured specification.

Tasks:

1. Choose a small system, such as a library management application.
2. Identify stakeholders.
3. Gather functional requirements.
4. Define non-functional requirements.
5. Write user stories.
6. Define acceptance criteria.
7. Create a requirements traceability matrix.

Deliverables:

- SRS.
- User stories.
- Acceptance criteria.
- Traceability matrix.

## Lab 2 — Agile and Scrum Simulation

**Objective:** Practice iterative planning and delivery.

Tasks:

1. Create a product backlog.
2. Prioritize backlog items.
3. Define a Sprint Goal.
4. Select Sprint work.
5. Create a Sprint board.
6. Simulate daily progress.
7. Conduct a review and retrospective.

Deliverables:

- Product backlog.
- Sprint backlog.
- Burndown chart.
- Retrospective notes.

## Lab 3 — Kanban Workflow

**Objective:** Understand flow and WIP management.

Tasks:

1. Create a Kanban board.
2. Define workflow states.
3. Apply WIP limits.
4. Track lead time and cycle time.
5. Identify bottlenecks.
6. Adjust the workflow.

Deliverables:

- Kanban board.
- Flow metrics.
- Improvement proposal.

## Lab 4 — System Architecture Design

**Objective:** Design a moderately complex application.

Tasks:

1. Define requirements.
2. Estimate workload.
3. Draw a C4 context diagram.
4. Define components and interfaces.
5. Identify databases and messaging components.
6. Model failure scenarios.
7. Document architecture decisions.

Deliverables:

- Context and container diagrams.
- Component diagram.
- Architecture Decision Records.

## Lab 5 — REST API Engineering

**Objective:** Design and implement a documented API.

Suggested tools:

- Python and FastAPI or Django REST Framework.
- PostgreSQL.
- OpenAPI/Swagger.
- Insomnia or Postman.

Tasks:

1. Define resource models.
2. Implement CRUD operations.
3. Add validation.
4. Implement pagination.
5. Define error responses.
6. Add authentication and authorization.
7. Write integration tests.
8. Document the API.

Deliverables:

- API implementation.
- OpenAPI specification.
- Test suite.

## Lab 6 — Design Patterns and SOLID

**Objective:** Improve an intentionally poorly structured application.

Tasks:

1. Identify responsibility violations.
2. Find unnecessary coupling.
3. Introduce interfaces.
4. Apply dependency inversion.
5. Use suitable patterns.
6. Add regression tests.
7. Compare the original and refactored design.

Deliverables:

- Refactored source.
- Design explanation.
- Tests.

## Lab 7 — Git Collaboration

**Objective:** Practice professional version control.

Tasks:

1. Create a repository.
2. Establish a branch workflow.
3. Implement a small feature.
4. Create a pull request.
5. Conduct a code review.
6. Resolve a merge conflict.
7. Tag a release.

Deliverables:

- Repository history.
- Pull request.
- Review notes.
- Release tag.

## Lab 8 — Unit and Integration Testing

**Objective:** Build a layered test strategy.

Tasks:

1. Write unit tests.
2. Test validation and error cases.
3. Mock external dependencies.
4. Start a local database.
5. Write integration tests.
6. Measure coverage.
7. Analyze uncovered branches.

Suggested tools:

- pytest.
- JUnit.
- GoogleTest.
- Testcontainers.

Deliverables:

- Unit tests.
- Integration tests.
- Coverage report.

## Lab 9 — Property-Based Testing and Fuzzing

**Objective:** Discover edge cases through automated input generation.

Tasks:

1. Choose a parser or data transformation function.
2. Define expected properties.
3. Generate random inputs.
4. Apply shrinking to failures.
5. Run a local fuzzing campaign.
6. Investigate and fix discovered defects.

Suggested tools:

- Hypothesis.
- proptest.
- AFL++.
- libFuzzer.
- AddressSanitizer.

Deliverables:

- Property tests.
- Reproducible failure cases.
- Fuzzing report.

## Lab 10 — CI/CD Pipeline

**Objective:** Automate software validation and delivery.

Tasks:

1. Create a Git repository.
2. Configure formatting and linting.
3. Add unit and integration tests.
4. Build an artifact.
5. Scan dependencies.
6. Deploy to a local staging environment.
7. Add a rollback procedure.

Suggested tools:

- GitHub Actions or GitLab CI.
- Docker.
- Trivy.
- SonarQube or equivalent.

Deliverables:

- Pipeline configuration.
- Build artifact.
- Test reports.
- Deployment procedure.

## Lab 11 — Observability

**Objective:** Instrument an application for operational visibility.

Tasks:

1. Add structured logging.
2. Export application metrics.
3. Add distributed tracing.
4. Create dashboards.
5. Define service-level indicators.
6. Create alerts.
7. Simulate an application failure.

Suggested tools:

- OpenTelemetry.
- Prometheus.
- Grafana.
- Jaeger.
- Loki.

Deliverables:

- Instrumented application.
- Dashboard.
- Trace examples.
- Alert rules.

## Lab 12 — SRE and Incident Response

**Objective:** Practice reliability engineering.

Tasks:

1. Define an SLI.
2. Establish an SLO.
3. Calculate the error budget.
4. Simulate a service outage.
5. Follow an incident response process.
6. Restore the service.
7. Write a blameless postmortem.

Deliverables:

- SLO document.
- Incident timeline.
- Postmortem.
- Corrective action plan.

## Lab 13 — Secure SDLC

**Objective:** Integrate security checks into a development workflow.

Tasks:

1. Threat-model a small API.
2. Identify trust boundaries.
3. Add input validation.
4. Use parameterized database queries.
5. Add authentication and authorization.
6. Scan dependencies.
7. Run static analysis.
8. Add secret scanning.
9. Review security logs.

Suggested tools:

- Semgrep.
- CodeQL.
- OWASP ZAP.
- Trivy.
- Gitleaks.
- Dependency-Check.

Deliverables:

- Threat model.
- Security test report.
- Remediation record.

## Lab 14 — Platform Engineering and GitOps

**Objective:** Build a small internal development platform.

Tasks:

1. Containerize an application.
2. Define infrastructure declaratively.
3. Create reusable project templates.
4. Configure deployment manifests.
5. Set up a GitOps controller.
6. Deploy to a local Kubernetes cluster.
7. Observe configuration reconciliation.

Suggested tools:

- Docker.
- Kubernetes.
- kind or Minikube.
- Helm.
- Argo CD.
- OpenTofu.

Deliverables:

- Infrastructure definitions.
- Deployment manifests.
- Platform documentation.

## Lab 15 — AI-Assisted and Agentic Development

**Objective:** Evaluate AI assistance under controlled engineering conditions.

Tasks:

1. Select a small open-source project or isolated repository.
2. Give an AI assistant a clearly scoped issue.
3. Ask it to analyze the existing architecture.
4. Review its implementation plan.
5. Allow changes only in a controlled workspace.
6. Inspect every diff.
7. Run tests independently.
8. Check dependencies and security.
9. Compare the result with a human-led baseline.

Evaluation criteria:

- Correctness.
- Maintainability.
- Test quality.
- Security.
- Time saved.
- Human review effort.
- Reproducibility.

Deliverables:

- Task specification.
- Agent execution record.
- Code review.
- Test results.
- Evaluation report.

## Lab 16 — Capstone: Production-Style Application

**Objective:** Combine the major software engineering disciplines into one project.

Suggested system: A small transaction management platform.

### Suggested architecture

```
                 Web / Mobile Client
                         |
                         v
                    API Gateway
                         |
               +---------+---------+
               |                   |
               v                   v
          Auth Service       Transaction API
                                   |
                         +---------+---------+
                         |                   |
                         v                   v
                    PostgreSQL          Message Broker
                         |                   |
                         v                   v
                    Transaction         Notification
                       Data               Worker
                         |
                         v
                    Reporting
```

### Required engineering artifacts

- Requirements specification.
- Architecture diagrams.
- ADRs.
- Data model.
- API specification.
- Git repository.
- Unit and integration tests.
- CI/CD pipeline.
- Security assessment.
- Deployment manifests.
- Observability dashboards.
- Incident response runbook.
- SLO definition.
- Release notes.

### Completion criteria

- Requirements are traceable to tests.
- Architecture decisions are documented.
- APIs are validated and documented.
- Database changes are managed through migrations.
- Automated tests execute in CI.
- Dependencies and secrets are checked.
- Deployment is repeatable.
- Logs, metrics, and traces are available.
- Failures can be detected and investigated.
- The system has a documented recovery procedure.

---

# 15.13 Mastery Checklist

## Process Engineering

- Explain SDLC phases and deliverables.
- Compare Waterfall, V-model, Spiral, and Agile.
- Explain Agile values and principles.
- Understand Scrum roles, artifacts, and events.
- Understand Kanban, WIP, and flow metrics.
- Explain DevOps and DevSecOps.
- Write functional and non-functional requirements.
- Create a requirements traceability matrix.

## Architecture and Design

- Explain system design and capacity estimation.
- Compare monoliths and microservices.
- Understand layered, clean, and hexagonal architecture.
- Explain event-driven architecture and CQRS.
- Design REST APIs and understand GraphQL and gRPC.
- Recognize common design patterns.
- Apply SOLID principles.
- Understand strategic and tactical DDD.
- Read UML and C4 diagrams.

## Development Engineering

- Understand centralized and distributed version control.
- Explain Git's object model.
- Use branching, merging, rebasing, and reverting.
- Understand Git workflows.
- Conduct constructive code reviews.
- Refactor without changing behavior.
- Identify and manage technical debt.
- Write useful technical documentation.
- Understand static analysis.
- Understand formal specification and verification.

## Quality Engineering

- Explain testing levels.
- Write unit and integration tests.
- Understand E2E testing.
- Apply property-based testing.
- Understand fuzzing and sanitizers.
- Design a CI/CD pipeline.
- Understand build systems.
- Apply feature flags appropriately.
- Understand software quality attributes.

## Operations Engineering

- Understand logs, metrics, and traces.
- Instrument an application.
- Define useful alerts.
- Understand SLI, SLO, and SLA.
- Calculate error budgets.
- Understand incident response.
- Write a blameless postmortem.
- Apply resilience patterns.
- Understand secure SDLC.

## Advanced Engineering

- Explain scalability and performance.
- Understand platform engineering.
- Understand GitOps.
- Understand chaos engineering.
- Evaluate AI-assisted coding.
- Understand agentic development workflows.
- Design controlled AI coding environments.
- Complete an integrated engineering capstone.

---

# 15.14 Quick Revision

| Concept                  | Core idea                                          |
| ------------------------ | -------------------------------------------------- |
| SDLC                     | Software lifecycle                                 |
| Waterfall                | Sequential development                             |
| V-model                  | Development and testing correspondence             |
| Agile                    | Iterative adaptation                               |
| Scrum                    | Sprint-based framework                             |
| Kanban                   | Visual workflow and WIP limits                     |
| DevOps                   | Development and operations collaboration           |
| Requirements Engineering | Define what to build                               |
| System Design            | Define system components and trade-offs            |
| Architecture             | Organize software structure                        |
| REST                     | Resource-oriented HTTP interface                   |
| GraphQL                  | Client-directed data queries                       |
| gRPC                     | Contract-based remote procedure calls              |
| Design Patterns          | Reusable design solutions                          |
| SOLID                    | Five object-oriented design principles             |
| DDD                      | Domain-centered software modeling                  |
| UML                      | Software modeling language                         |
| Git                      | Distributed version control                        |
| Code Review              | Peer evaluation of changes                         |
| Refactoring              | Improve structure without changing behavior        |
| Technical Debt           | Future cost of engineering shortcuts               |
| Static Analysis          | Examine code without execution                     |
| Formal Methods           | Mathematical specification and verification        |
| Unit Testing             | Test individual units                              |
| Integration Testing      | Test component interactions                        |
| E2E Testing              | Test complete workflows                            |
| Property-Based Testing   | Verify properties over generated inputs            |
| Fuzzing                  | Explore unexpected inputs                          |
| CI/CD                    | Automate integration and delivery                  |
| Build Systems            | Automate software construction                     |
| Feature Flags            | Control behavior independently of deployment       |
| Observability            | Infer internal state from outputs                  |
| SRE                      | Engineer operational reliability                   |
| SLI                      | Reliability measurement                            |
| SLO                      | Reliability target                                 |
| SLA                      | Formal service commitment                          |
| Incident Response        | Detect, mitigate, recover, learn                   |
| Platform Engineering     | Build internal developer platforms                 |
| GitOps                   | Reconcile desired state from Git                   |
| Chaos Engineering        | Test resilience through controlled failure         |
| AI-Assisted Development  | Use AI to accelerate engineering tasks             |
| Agentic Engineering      | AI agents execute multi-step development workflows |

---

# 15.15 Key Mental Models

1. **SDLC:** Software is developed, delivered, and evolved through a lifecycle.
2. **Agile:** Short feedback loops reduce the cost of discovering incorrect assumptions.
3. **Scrum:** Fixed-length Sprints organize iterative delivery.
4. **Kanban:** Limit WIP to improve flow and predictability.
5. **DevOps:** Software delivery and operation are shared engineering responsibilities.
6. **Requirements:** Good implementation begins with clear, testable expectations.
7. **Architecture:** Every design choice creates trade-offs.
8. **SOLID:** Organize object-oriented code to accommodate change.
9. **DDD:** Model business complexity using shared language and explicit boundaries.
10. **Git:** Version history enables collaboration and controlled change.
11. **Refactoring:** Improve internal design while preserving behavior.
12. **Testing:** Different test levels expose different classes of defects.
13. **CI/CD:** Automate feedback and delivery.
14. **Observability:** Logs, metrics, and traces reveal system behavior.
15. **SRE:** Reliability is an engineering objective that must be measured.
16. **Security Engineering:** Security must be integrated throughout the lifecycle.
17. **Platform Engineering:** Reusable internal capabilities improve developer productivity.
18. **Agentic Engineering:** Autonomous tools require constraints, verification, and human accountability.

---

# 15.16 Transition to Next Topic

## Next: 16 · SECURITY & CRYPTOGRAPHY

Software Engineering explains how software is specified, designed, developed, tested, deployed, and maintained.

Security and Cryptography examine how software, data, identities, communications, and infrastructure are protected against unauthorized access, manipulation, disclosure, and disruption.

The next topic will cover:

- Security foundations and principles.
- CIA triad and security models.
- Threat modeling and risk management.
- Cryptographic foundations.
- Symmetric and asymmetric cryptography.
- Hash functions and message authentication.
- Digital signatures and PKI.
- TLS and secure communication.
- Authentication and authorization.
- Access control models.
- Secure protocols.
- Key management and hardware security modules.
- Application and infrastructure security.
- Privacy engineering.
- Modern cryptography and post-quantum security.

**Transition:** From engineering reliable software to engineering trustworthy and secure software.

Add explicit modularity and coupling metricsClarify system versus software architecture