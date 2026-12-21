# 13 · DISTRIBUTED SYSTEMS

## 13.1 Foundations

### Distributed System Basics

**Definition:** A distributed system is a collection of independent computers that communicates through a network and coordinates its activities to provide a unified service or appear as a single coherent system.

**Core characteristics:**
- Multiple autonomous nodes
- Network-based communication
- Concurrent execution
- Independent memory and local state
- Partial failures
- No globally shared clock
- Coordination and consistency requirements

**Why distribute:**

| Goal | Explanation |
|---|---|
| Scalability | Increase capacity by adding nodes |
| Availability | Continue serving requests during failures |
| Fault tolerance | Recover from node, disk, or network failures |
| Geographic distribution | Serve users closer to their location |
| Performance | Parallelize computation and data access |
| Cost efficiency | Use commodity or cloud infrastructure |
| Organizational autonomy | Allow independent teams to operate services |

**Challenges:**
- No shared memory or globally synchronized clock
- Unpredictable network latency
- Message loss, duplication, and reordering
- Partial failures
- Network partitions
- Concurrent updates
- Data replication and consistency
- Coordination overhead
- Security across trust boundaries
- Difficult debugging and observability

**Basic architecture:**

```text
                 Clients
                    |
              Load Balancer
                    |
          +---------+---------+
          |         |         |
       Node A    Node B    Node C
          |         |         |
          +---------+---------+
                    |
             Distributed Data
             +------+------+
             |      |      |
           DB-A   DB-B   DB-C
```

**Fallacies of distributed computing:**

1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. Topology does not change.
6. There is one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

**Recall:** *Many computers, one system.*

### Distributed System Types

| Type | Description | Examples |
|---|---|---|
| Client-server | Clients request services from servers | Web applications |
| Peer-to-peer | Nodes act as both clients and providers | BitTorrent |
| Cluster computing | Connected machines work as one system | HPC clusters |
| Grid computing | Distributed resources cooperate across domains | Scientific computing |
| Cloud computing | On-demand distributed infrastructure | AWS, Azure |
| Edge computing | Processing near data sources | IoT gateways |
| Fog computing | Intermediate compute layer between edge and cloud | Industrial IoT |
| Serverless | Managed execution of distributed functions | Cloud Functions |
| Federated systems | Independent administrative domains cooperate | Federated identity |

**Important distinction:**
- A cluster usually operates under coordinated administration.
- A grid may span multiple organizations and administrative domains.
- A cloud provides elastic, managed resources.
- Edge computing moves processing closer to the source of data.

### CAP Theorem

**Statement:** During a network partition, a distributed data system cannot simultaneously guarantee both linearizable consistency and availability for every request.

The three properties:

- **Consistency (C):** Operations behave as though there is one up-to-date copy of the data, commonly interpreted as linearizability.
- **Availability (A):** Every request to a non-failing node receives a non-error response.
- **Partition tolerance (P):** The system continues operating despite communication failures that divide nodes into groups.

**Important:** CAP does not mean a system permanently chooses only two properties. The meaningful trade-off appears when a partition occurs.

**Partition example:**

```text
          Client
             |
       Network Partition
          /       \
         /         \
      Node A      Node B
      Value=10    Value=10
```

A client updates Node A to 20, but Node B cannot receive the update.

- A consistency-oriented system may reject or delay a request to Node B.
- An availability-oriented system may allow Node B to answer using its local state, potentially returning stale data.

**Common classifications:**

| Classification | Partition behavior | Typical design tendency |
|---|---|---|
| CP | Reject or delay operations that cannot be safely completed | Consistency over availability |
| AP | Continue responding, possibly with stale or divergent data | Availability over immediate consistency |
| CA | Assumes no relevant partitions | Generally a non-partitioned or single-node abstraction |

Examples are architectural tendencies, not permanent labels:
- MongoDB replica sets can prioritize consistency for certain operations while sacrificing availability during some failures.
- Cassandra supports tunable consistency levels and can be configured for different trade-offs.
- DynamoDB offers configurable consistency behavior, including strongly consistent reads for supported operations.
- Google Spanner provides externally consistent transactions using specialized clock and coordination mechanisms.

**PACELC theorem:**

Extends CAP by considering normal operation as well as partitions.

- **P:** During a partition, choose between Availability and Consistency.
- **E:** Else, choose between Latency and Consistency.

```text
                 Distributed System
                         |
                 Network partition?
                    /        \
                  Yes         No
                   |           |
               A or C       L or C
```

**Recall:** *Partition forces a consistency–availability trade-off.*

### Consistency Models

Consistency models describe what values a read may observe after writes occur.

| Model | Meaning |
|---|---|
| Strong consistency | Reads observe the latest completed write according to the system's defined ordering |
| Linearizability | Each operation appears instantaneous and respects real-time ordering |
| Sequential consistency | Operations appear in one global order that preserves each process's program order |
| Causal consistency | Causally related operations are observed in causal order |
| Eventual consistency | Replicas converge if updates stop and communication resumes |
| Read-your-writes | A client sees its own completed writes |
| Monotonic reads | A client does not move backward to older observed state |
| Monotonic writes | A client's writes are applied in their issued order |
| Session consistency | Provides selected guarantees within a client session |

**Linearizability vs sequential consistency:**

- Linearizability respects real-time ordering between completed operations.
- Sequential consistency preserves process program order but does not necessarily respect real-time ordering.

**Causal ordering example:**

```text
Client A: Write(Post)
                 |
                 v
Client B:       Read(Post)
                 |
                 v
Client B:       Write(Comment)
```

The comment depends on the post. A causally consistent system must not expose the comment without respecting the causal dependency.

**Trade-off:** Stronger guarantees can require additional coordination, increasing latency or reducing availability under failure. The cost depends on topology, workload, and implementation.

**Recall:** *Consistency defines which histories are allowed.*

---

## 13.2 Data Management

### Replication

**Definition:** Replication maintains copies of data or computation across multiple nodes.

**Objectives:**
- Improve availability
- Improve durability
- Scale read operations
- Reduce geographic access latency
- Support disaster recovery

**Replication topologies:**

**1. Leader-follower replication**

One leader accepts writes and propagates changes to followers.

```text
             Writes
               |
             Leader
            /  |  \
           v   v   v
        Follower A
        Follower B
        Follower C
```

Advantages:
- Simple write coordination
- Easier conflict management
- Followers can serve reads

Limitations:
- Leader can become a bottleneck.
- Failover requires leader election or another coordination mechanism.
- Followers may serve stale data.

**2. Multi-leader replication**

Multiple nodes accept writes and exchange updates.

```text
       Leader A <----> Leader B
           ^                ^
           |                |
           v                v
       Clients A        Clients B
```

Advantages:
- Geographic write availability
- Reduced write latency for remote clients

Limitations:
- Concurrent writes may conflict.
- Conflict resolution becomes necessary.
- Replication topology is more complex.

**3. Leaderless replication**

Clients can write to multiple replicas without a single permanent leader.

Commonly associated with Dynamo-style systems.

```text
              Client
                 |
          +------+------+ 
          |      |      |
          v      v      v
        Node A Node B Node C
```

Uses:
- Quorum reads and writes
- Versioning
- Read repair
- Hinted handoff
- Anti-entropy synchronization

### Synchronous and Asynchronous Replication

**Synchronous replication:**
- A write waits for required replica acknowledgments.
- Can provide stronger durability or consistency guarantees.
- Increases write latency.
- May reduce availability if required replicas are unreachable.

**Asynchronous replication:**
- A write can complete before replicas receive it.
- Usually offers lower write latency.
- Replicas can temporarily diverge.
- A failure can lose updates that have not yet replicated.

**Semi-synchronous replication:** Waits for acknowledgment from a selected subset of replicas or uses a hybrid acknowledgment policy.

### Quorum Replication

A quorum is the minimum number of replicas whose responses are required for an operation.

For a system with \(N\) replicas:

- \(W\): Number of acknowledgments required for a write.
- \(R\): Number of replicas consulted for a read.

A common quorum condition is:

\[
R+W>N
\]

This ensures read and write quorums overlap.

For write-write quorum intersection:

\[
2W>N
\]

**Example:**

For \(N=3\):

\[
W=2,\quad R=2
\]

\[
R+W=4>3
\]

The read and write sets must overlap.

**Important:** Quorum intersection alone does not guarantee linearizability. Version ordering, concurrent writes, repair behavior, failure handling, and the consistency protocol also matter.

### Replication Conflict Resolution

Common strategies:

| Strategy | Description |
|---|---|
| Last-write-wins | Select update with greatest timestamp or version |
| Version vectors | Track causal history |
| Application-level merge | Business logic resolves conflicting values |
| CRDT merge | Mathematically defined merge produces convergent state |
| Conflict-free single-writer ownership | Assign one authoritative writer per key or partition |

**Problem with last-write-wins:** Physical clocks can drift. Two concurrent writes may be ordered incorrectly if timestamps are not reliable or the application semantics are more complex than a single scalar value.

**Recall:** *Replication creates copies; consistency determines how they behave.*

### Sharding (Partitioning)

**Definition:** Sharding divides a dataset into smaller partitions distributed across multiple nodes.

```text
              Complete Dataset
                     |
          +----------+----------+
          |          |          |
        Shard 1    Shard 2    Shard 3
          |          |          |
        Node A     Node B     Node C
```

**Partitioning strategies:**

**1. Range partitioning**

Keys are assigned based on ranges.

```text
A-F  -> Shard 1
G-M  -> Shard 2
N-S  -> Shard 3
T-Z  -> Shard 4
```

Advantages:
- Efficient range queries
- Natural ordering

Disadvantages:
- Hotspots when some ranges receive disproportionate traffic.
- Uneven data distribution.

**2. Hash partitioning**

A hash function determines the partition.

\[
partition = hash(key)\bmod N
\]

Advantages:
- Generally distributes keys more uniformly.
- Reduces range-based hotspots.

Disadvantages:
- Range queries may require contacting many shards.
- Changing the number of shards can remap many keys.

**3. Directory-based partitioning**

A metadata service maps keys or key ranges to partitions.

```text
          Client
             |
       Partition Map
         /   |   \
        v    v    v
      Node A Node B Node C
```

Advantages:
- Flexible placement
- Supports custom partition allocation

Disadvantages:
- Directory availability and consistency become important.

**4. Consistent hashing**

Maps nodes and keys into a logical hash ring.

```text
             Hash Ring
          .-------------.
       N1                 N2
        \                 /
         \               /
          \             /
       N4  \           / N3
            '---------'
```

When nodes join or leave, only a subset of keys needs reassignment.

**Virtual nodes:** Each physical node owns multiple positions on the ring, improving distribution.

**Challenges of sharding:**
- Hot partitions
- Cross-shard transactions
- Rebalancing
- Distributed joins
- Global ordering
- Schema changes
- Uneven storage growth
- Routing and metadata management

**Recall:** *Replication copies data; sharding divides data.*

### Data Locality and Partitioning Design

Good partitioning attempts to keep related data close together.

**Consider:**
- Query patterns
- Read/write frequency
- Data growth
- Geographic location
- Tenant boundaries
- Transaction boundaries
- Hot-key behavior
- Regulatory data residency requirements

**Denormalization:** Duplicating selected data to avoid expensive cross-partition joins.

**Trade-off:** Faster reads may create more complex updates and consistency requirements.

**Recall:** *Partition around the access pattern.*

---

## 13.3 Consensus and Coordination

### Consensus

**Definition:** Consensus is the process by which distributed nodes agree on a value or a sequence of decisions despite failures.

**Core properties:**

1. **Agreement:** Correct nodes do not decide different values.
2. **Validity:** A decided value satisfies the protocol's validity requirements.
3. **Termination:** Correct nodes eventually decide, under the algorithm's timing and failure assumptions.

Consensus is foundational for:
- Replicated state machines
- Distributed configuration
- Leader election
- Metadata management
- Coordination services
- Consistent replicated logs

### FLP Impossibility

**FLP theorem:** In a fully asynchronous distributed system, no deterministic consensus algorithm can guarantee termination in every execution if even one process may crash.

**Why it matters:**
- Network delay cannot always be distinguished from node failure.
- A slow node may appear dead.
- Timeout values cannot prove that a process has crashed.
- Practical systems introduce timing assumptions, failure detectors, or randomized techniques.

**Important:** FLP does not say consensus is impossible in practice. It establishes limits on unconditional guarantees under a specific asynchronous model.

**Recall:** *A slow node may look like a failed node.*

### Paxos

**Definition:** Paxos is a family of consensus protocols designed to reach agreement despite certain node failures.

**Classic roles:**
- **Proposer:** Suggests a value.
- **Acceptor:** Votes on proposals.
- **Learner:** Learns the chosen value.

**Simplified phases:**

```text
Proposer
   |
   | Phase 1: Prepare
   v
Acceptors
   |
   | Promise / prior accepted value
   v
Proposer
   |
   | Phase 2: Accept
   v
Acceptors
   |
   | Accepted
   v
Learners learn chosen value
```

**Core concepts:**
- Proposal numbers
- Quorums
- Promises
- Accepted values
- Safety through quorum intersection

**Multi-Paxos:** Optimizes repeated consensus decisions by establishing a stable leader.

**Strengths:**
- Strong theoretical foundation
- Fault-tolerant agreement
- Used as a basis for replicated coordination systems

**Challenges:**
- Complex protocol reasoning
- Subtle implementation details
- Difficult debugging

### Raft

**Definition:** Raft is a consensus algorithm designed to make replicated-log consensus easier to understand and implement.

**Roles:**

| Role | Responsibility |
|---|---|
| Leader | Accepts client requests and coordinates replication |
| Follower | Receives log entries and responds to RPCs |
| Candidate | Requests votes during leader election |

**Raft architecture:**

```text
                 Client
                    |
                    v
                 Leader
                /  |  \
               v   v   v
           Follower Follower Follower
```

**Raft operation:**

1. Leader election
2. Log replication
3. Safety and commitment
4. Membership changes

**Leader election:**

```text
Follower
   |
   | Election timeout
   v
Candidate
   |
   | Request votes
   v
Majority?
  /    \
Yes     No
 |       |
 v       v
Leader  Retry election
```

**Terms:** Logical epochs used to distinguish leadership periods.

Each term can have at most one elected leader under Raft's safety rules.

**Log replication:**

- Leader receives a client command.
- Leader appends it to its local log.
- Leader sends entries to followers.
- Followers append and acknowledge.
- The leader commits entries when the protocol's commitment conditions are satisfied.
- Committed entries are applied to the state machine.

**Raft safety concepts:**
- Election restriction
- Log matching property
- Leader completeness
- State machine safety
- Majority-based commitment

**Important:** A replicated log entry is not necessarily committed merely because one follower has received it. Commitment depends on Raft's quorum and log-term rules.

### Consensus vs Replication

| Concept | Purpose |
|---|---|
| Replication | Maintain copies of state |
| Consensus | Agree on decisions or ordered log entries |
| Replicated state machine | Execute the same ordered commands on replicas |
| Leader election | Select a coordinator |
| Quorum | Establish sufficient agreement among nodes |

**Replicated state machine model:**

```text
             Ordered Command Log
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Replica A   Replica B   Replica C
          |           |           |
          v           v           v
       State A     State B     State C
```

If replicas begin with equivalent state and execute the same deterministic commands in the same order, they produce equivalent state.

### Leader Election

**Purpose:** Select a coordinator for tasks such as writes, scheduling, or membership management.

**Bully algorithm:**
- Nodes have unique identifiers.
- A node detecting leader failure contacts higher-ID nodes.
- The highest eligible ID eventually becomes coordinator, assuming communication and failure-detection conditions permit it.

**Ring algorithm:**
- Nodes form a logical ring.
- Election messages circulate.
- Nodes participate in selecting a coordinator.

**Raft election:**
- Followers use election timeouts.
- A follower becomes a candidate.
- Candidates request votes.
- A candidate receiving a majority becomes leader.

**Practical challenge:** Split-brain leadership.

A split-brain scenario occurs when multiple nodes believe they are authoritative. Systems use quorum rules, terms, leases, and fencing mechanisms to prevent stale leaders from performing unsafe operations.

**Fencing token:** A monotonically increasing token that lets a resource reject operations from an outdated leader.

**Recall:** *Election selects a coordinator; fencing prevents stale coordinators from acting.*

### Distributed Locks and Coordination

**Distributed lock:** A coordination mechanism that grants exclusive access to a shared resource across nodes.

**Common approaches:**
- Database-backed locks
- Redis-based locks
- ZooKeeper ephemeral nodes
- etcd leases
- Consul sessions

**Important hazards:**
- Lock expiration
- Network partitions
- Client pauses
- Stale lock holders
- Clock assumptions
- Duplicate execution

**Lease:** A lock or ownership grant that expires after a defined period unless renewed.

**Fencing:** Protects the resource itself from stale owners, even when a client incorrectly believes it still holds a lock.

**Recall:** *A lock coordinates ownership; fencing protects the resource.*

---

## 13.4 Time, Ordering, and Causality

### Physical Clocks

Distributed nodes have independent clocks.

**Clock drift:** The rate of a local clock differs from real time.

**Clock skew:** Two clocks show different times at a particular moment.

**Clock synchronization:**
- NTP: Network Time Protocol
- PTP: Precision Time Protocol
- GPS-based time sources
- Hardware clocks and timestamping

**Challenges:**
- Network delay
- Clock drift
- Asymmetric communication
- Leap seconds and clock corrections
- Virtual machine scheduling
- Host suspension and migration

**Important:** Synchronized physical clocks do not automatically establish a reliable total order of distributed events.

**Recall:** *Wall-clock time is not causal order.*

### Lamport Logical Clocks

**Purpose:** Establish a logical ordering of events.

Each process maintains a counter.

**Rules:**

1. Increment the local counter before each event.
2. Attach the counter to outgoing messages.
3. On receiving a message with timestamp \(T\), update:

\[
L = \max(L,T)+1
\]

**Happened-before relation:**

If event A causally precedes event B:

\[
A\rightarrow B
\]

Then:

\[
L(A)<L(B)
\]

However, the reverse is not guaranteed. A lower Lamport timestamp does not prove causality.

**Use cases:**
- Event ordering
- Distributed logs
- Coordination protocols
- Debugging

### Vector Clocks

**Definition:** Vector clocks use a vector of logical counters to represent causal history.

For \(N\) nodes, each node maintains a vector of \(N\) counters.

**Rules:**
- Increment the local component for an event.
- Attach the vector to outgoing messages.
- On receive, take the element-wise maximum and increment the receiver's own component.

**Example:**

```text
A = [1,0,0]
B = [1,1,0]
C = [0,0,1]
```

Comparison:

\[
V_1 < V_2
\]

if every component of \(V_1\) is less than or equal to the corresponding component of \(V_2\), and at least one component is strictly smaller.

If neither vector dominates the other:

\[
V_1 \parallel V_2
\]

The events are concurrent.

**Use cases:**
- Detecting concurrent updates
- Conflict detection
- Causal consistency
- Distributed version tracking

**Limitations:**
- Vector size grows with the number of tracked participants.
- Membership changes complicate representation.
- Large systems may use optimized causal metadata.

### Hybrid Logical Clocks

**Definition:** Hybrid Logical Clocks (HLCs) combine physical timestamps with logical counters.

They provide timestamps that remain close to physical time while preserving useful logical ordering properties.

**Benefits:**
- More compact than full vector clocks
- Useful for distributed database transactions
- Easier time-based indexing
- Better causal reasoning than raw wall-clock timestamps

**Recall:** *Lamport orders; vectors detect concurrency; HLC combines physical and logical time.*

### Event Ordering and Total Order

Distributed systems may require:
- Per-client ordering
- Per-partition ordering
- Causal ordering
- Global total ordering

**Total order:** Every pair of events is comparable under one common order.

Achieving global ordering generally requires coordination or a centralized sequencing mechanism.

**Examples:**
- A single leader assigning log positions
- Consensus-based replicated logs
- Global transaction ordering
- Sequenced event streams

**Trade-off:** Strong global ordering can reduce throughput and increase latency.

---

## 13.5 Conflict-Free Replicated Data Types

### CRDT Fundamentals

**Definition:** A Conflict-Free Replicated Data Type (CRDT) is a data structure designed to converge across replicas through well-defined operations or merge rules.

CRDTs support distributed updates without requiring every operation to coordinate immediately.

**Two major categories:**

1. **State-based CRDTs (CvRDTs):** Replicas exchange state and merge it.
2. **Operation-based CRDTs (CmRDTs):** Replicas exchange operations under defined delivery assumptions.

**State-based merge should satisfy:**
- Commutativity
- Associativity
- Idempotence

\[
a\sqcup b=b\sqcup a
\]

\[
(a\sqcup b)\sqcup c=a\sqcup(b\sqcup c)
\]

\[
a\sqcup a=a
\]

These properties make repeated, reordered state exchanges safe under the CRDT's assumptions.

### Common CRDT Types

| CRDT | Behavior |
|---|---|
| G-Counter | Grow-only counter |
| PN-Counter | Counter supporting increments and decrements |
| G-Set | Grow-only set |
| Two-phase set | Add/remove set with restricted re-add behavior |
| OR-Set | Observed-remove set |
| LWW-Register | Last-writer-wins register |
| MV-Register | Multi-value register |
| RGA | Replicated growable array for sequence-like data |

**G-Counter:**

Each replica maintains its own monotonically increasing component. The global value is the sum of components.

\[
Value=\sum_{i=1}^{N} counter_i
\]

**PN-Counter:**

Uses separate positive and negative grow-only counters.

\[
Value=P-N
\]

**G-Set:**

Replicas add elements. Merge is set union.

\[
S=S_1\cup S_2
\]

**OR-Set:**

Tracks additions using unique tags so that removal can target observed additions without incorrectly deleting concurrent additions.

**LWW-Register:**

Selects a value based on a timestamp or ordering token. Concurrent values are resolved using a deterministic tie-breaker.

### CRDT Limitations

- Not every data type has a simple CRDT implementation.
- Some operations require coordination to preserve business invariants.
- Metadata can grow.
- Deletions require careful handling.
- Convergence does not automatically guarantee application correctness.
- Physical-clock-based conflict resolution can be problematic.

**Use cases:**
- Collaborative editing
- Distributed counters
- Offline-first applications
- Shared sets and collections
- Multi-region replicated state

**Recall:** *CRDTs make convergence part of the data structure.*

---

## 13.6 Failure Models and Fault Tolerance

### Failure Models

| Failure | Description |
|---|---|
| Crash-stop | Node halts permanently |
| Crash-recovery | Node halts and later restarts |
| Omission | Messages or operations are omitted |
| Timing | Responses violate timing assumptions |
| Network partition | Nodes cannot communicate across a network boundary |
| Byzantine | Node behaves arbitrarily, potentially maliciously |

**Fail-stop:** A node fails in a way that can be reliably detected by other nodes.

**Crash-stop:** The node stops, but others may not immediately know it has failed.

**Partial failure:** One component fails while other components continue operating.

Partial failure is one of the defining challenges of distributed systems.

### Fault Tolerance Techniques

**1. Redundancy**
- Multiple servers
- Multiple network paths
- Replicated storage
- Redundant power and connectivity

**2. Replication**
- Data replicas
- Service replicas
- State machine replication

**3. Checkpointing**
- Periodically save system state.
- Recover from a previous checkpoint after failure.

**4. Retry**
- Repeat failed operations when safe.
- Use bounded retry policies and backoff.

**5. Failover**
- Switch to a standby node or alternate service.

**6. Graceful degradation**
- Disable nonessential features while preserving critical functions.

**7. Bulkheads**
- Isolate failures so one component does not exhaust all shared resources.

**8. Circuit breakers**
- Temporarily stop requests to an unhealthy dependency.

**9. Health checks**
- Detect unhealthy processes and dependencies.

### Failure Detection

A failure detector uses observations such as:
- Heartbeats
- Timeouts
- Missed acknowledgments
- Health endpoints
- Quorum responses
- Resource metrics

**Important:** A timeout indicates suspicion, not proof of failure.

**Heartbeat example:**

```text
Node A ---- heartbeat ----> Node B
Node A ---- heartbeat ----> Node B
Node A ---- heartbeat ----> Node B

           No heartbeat
                 |
                 v
          Suspect Node A
```

### Retry and Backoff

**Exponential backoff:**

\[
delay_n=\min(maxDelay,baseDelay\times 2^n)
\]

**Jitter:** Add random variation to retry delays to avoid synchronized retry storms.

**Retry policy should define:**
- Retryable errors
- Maximum attempts
- Maximum elapsed time
- Backoff strategy
- Idempotency requirements
- Dead-letter handling
- Cancellation behavior

**Important:** Retrying a non-idempotent operation can produce duplicate effects.

### Idempotency

An operation is idempotent if repeating it has the same effect as executing it once.

\[
f(f(x))=f(x)
\]

Examples:
- Setting a configuration value to a fixed value
- Reading a resource
- Updating a resource using a carefully designed idempotent operation

**Idempotency key:** A unique request identifier used to recognize duplicate submissions.

```text
Client
  |
  | Request + Idempotency-Key
  v
Service
  |
  +---- Key already processed? ---- Yes ---> Return stored result
  |
  No
  |
  v
Execute operation
  |
  v
Persist result and key
  |
  v
Return response
```

**Recall:** *Failures are inevitable; duplicate effects are often preventable.*

---

## 13.7 Byzantine Fault Tolerance

### Byzantine Faults

**Definition:** A Byzantine fault occurs when a node behaves arbitrarily, including sending inconsistent messages, lying, or acting maliciously.

Unlike crash failures, Byzantine failures cannot be assumed to be simple shutdowns.

**Examples:**
- A compromised replica sends different values to different nodes.
- A faulty validator signs conflicting proposals.
- A malicious node manipulates protocol messages.

### Byzantine Fault Tolerance

For classical Byzantine consensus under standard assumptions, tolerating \(f\) Byzantine nodes generally requires:

\[
N\geq 3f+1
\]

For example:

| Byzantine faults \(f\) | Minimum nodes \(N\) |
|---:|---:|
| 1 | 4 |
| 2 | 7 |
| 3 | 10 |
| 4 | 13 |

The requirement depends on the communication model, synchrony assumptions, authentication model, and protocol.

### PBFT

**Practical Byzantine Fault Tolerance (PBFT):**

A classical protocol designed to achieve state machine replication in the presence of Byzantine faults.

**Simplified phases:**

1. Request
2. Pre-prepare
3. Prepare
4. Commit
5. Reply

```text
              Client Request
                    |
                    v
               Primary Node
                    |
              Pre-Prepare
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Replica  Replica  Replica
          |         |         |
          +---- Prepare -----+
                    |
                  Commit
                    |
             Execute Request
                    |
                    v
               Client Reply
```

**Challenges:**
- High communication overhead
- Membership management
- View changes
- Cryptographic authentication
- Scalability

### Modern BFT Protocols

| Protocol | Key idea |
|---|---|
| PBFT | Classical Byzantine state machine replication |
| Tendermint | BFT consensus with validators and voting rounds |
| HotStuff | Chained BFT protocol with streamlined communication |
| QBFT | Quorum-based Byzantine fault-tolerant consensus family |
| CometBFT | BFT consensus engine used in blockchain ecosystems |

**Use cases:**
- Permissioned blockchains
- Distributed ledgers
- Critical replicated services
- Multi-organization systems
- Systems where some participants cannot be fully trusted

**Recall:** *Crash tolerance handles stopped nodes; BFT handles arbitrary behavior.*

---

## 13.8 Distributed Transactions

### Distributed Transaction Fundamentals

**Definition:** A distributed transaction coordinates changes across multiple services, databases, or nodes.

**Challenges:**
- Partial commit
- Network interruption
- Participant failure
- Duplicate messages
- Deadlocks
- Long-running operations
- Isolation across data stores

**ACID properties:**

| Property | Meaning |
|---|---|
| Atomicity | All transaction effects commit or none do |
| Consistency | Database invariants remain valid |
| Isolation | Concurrent operations follow defined isolation semantics |
| Durability | Committed changes survive failures |

Distributed transactions attempt to preserve these properties across multiple participants.

### Two-Phase Commit (2PC)

**Definition:** A distributed atomic commit protocol coordinating a transaction across a coordinator and participants.

**Phase 1 — Prepare:**

1. Coordinator sends `PREPARE`.
2. Participants validate the transaction.
3. Participants persist enough state to commit later.
4. Participants vote `YES` or `NO`.

**Phase 2 — Commit or Abort:**

1. Coordinator collects votes.
2. If all participants vote YES, coordinator decides COMMIT.
3. Otherwise, coordinator decides ABORT.
4. Participants apply the decision and acknowledge it.

```text
              Coordinator
                   |
              PREPARE
           /       |       \
          v        v        v
       Node A   Node B   Node C
          |        |        |
         YES      YES      YES
          \        |       /
           \       |      /
                COMMIT
                   |
           +-------+-------+
           |       |       |
           v       v       v
         Commit  Commit  Commit
```

**Advantages:**
- Atomic commit decision
- Well-defined protocol
- Useful when strong cross-database transaction semantics are required

**Limitations:**
- Coordinator can become a bottleneck.
- Participants may hold locks while waiting.
- Coordinator failure can leave prepared participants blocked.
- Long network delays increase transaction duration.

**Important:** 2PC is an atomic commit protocol, not a consensus algorithm by itself.

### Three-Phase Commit (3PC)

Adds a pre-commit phase between prepare and commit.

**Phases:**
1. CanCommit
2. PreCommit
3. DoCommit

The additional phase attempts to reduce blocking under particular timing and failure assumptions.

**Limitation:** 3PC does not solve all failure scenarios, especially under arbitrary network partitions and fully asynchronous conditions.

### Saga Pattern

**Definition:** A saga is a sequence of local transactions coordinated through events or an orchestrator, with compensating actions for failures.

```text
T1: Create Order
       |
       v
T2: Reserve Inventory
       |
       v
T3: Process Payment
       |
       v
T4: Arrange Delivery
```

If T3 fails:

```text
T1 -> T2 -> T3 (Failure)
        |
        v
C2: Release Inventory
        |
        v
C1: Cancel Order
```

**Two coordination styles:**

- **Choreography:** Services react to events and trigger subsequent steps.
- **Orchestration:** A central saga coordinator directs the workflow.

**Compensation:** A business operation that semantically reverses or offsets an earlier operation. It is not necessarily a literal database rollback.

**Advantages:**
- Avoids long-lived distributed database locks.
- Works across independent services.
- Supports long-running workflows.

**Limitations:**
- Intermediate states are visible.
- Compensation may fail.
- Workflows require careful recovery design.
- Strict isolation is not automatically provided.

### Outbox Pattern

**Problem:** A service updates its database but fails before publishing the corresponding event.

This creates a database/message-broker inconsistency.

**Transactional outbox:**

1. Update business data.
2. Insert an event into an outbox table.
3. Commit both in one local transaction.
4. A publisher reads the outbox and publishes events.
5. Mark published events or retain delivery state.

```text
          Service
             |
       Local Database
        +---------+
        | Order   |
        | Outbox  |
        +---------+
             |
       Outbox Publisher
             |
             v
        Message Broker
             |
             v
        Other Services
```

**Important:** Outbox delivery is usually at least once. Consumers should handle duplicate messages safely.

### Idempotent Consumer

A consumer stores processed message IDs or uses an idempotent business operation to prevent duplicate effects.

**Typical pattern:**

```text
Receive Message
      |
      v
Already Processed?
   /       \
 Yes        No
  |          |
Return    Process
          |
          v
     Record Message ID
          |
          v
        Commit
```

**Recall:** *2PC coordinates atomic commit; sagas coordinate long-running business workflows; outbox protects event publication.*

---

## 13.9 Microservices and Distributed Architecture

### Microservices

**Definition:** Microservices architecture organizes an application as independently deployable services, each responsible for a bounded business capability.

**Characteristics:**
- Independent deployment
- Business capability boundaries
- API-based communication
- Independent scaling
- Data ownership
- Failure isolation
- Technology flexibility

**Example architecture:**

```text
                 API Gateway
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
   User Service   Order Service   Payment Service
       |              |              |
       v              v              v
    User DB        Order DB        Payment DB
                      |
                      v
                Message Broker
                      |
              +-------+-------+
              |               |
              v               v
        Inventory Service  Notification
```

**Benefits:**
- Independent development
- Independent deployment
- Selective scaling
- Technology diversity
- Organizational autonomy

**Challenges:**
- Distributed transactions
- Network failures
- Service discovery
- Observability
- Version compatibility
- Operational complexity
- Testing across services
- Security across service boundaries

### Monolith vs Microservices

| Dimension | Monolith | Microservices |
|---|---|---|
| Deployment | One application unit | Multiple service units |
| Communication | In-process calls | Network communication |
| Data | Often shared database | Usually service-owned data |
| Scaling | Often whole application | Individual services |
| Complexity | Lower distributed complexity | Higher operational complexity |
| Failure isolation | Often limited | Can be stronger with proper design |
| Development | Can become tightly coupled | Requires clear service boundaries |

**Important:** Microservices are not automatically better. A modular monolith may be simpler, cheaper, and more reliable for many applications.

### Domain-Driven Design

**Definition:** Domain-Driven Design (DDD) models software around business domains and their rules.

**Key concepts:**
- Domain
- Subdomain
- Bounded context
- Ubiquitous language
- Entity
- Value object
- Aggregate
- Aggregate root
- Domain event
- Context map

**Bounded context:** A boundary within which a domain model and its terminology have a consistent meaning.

**Example:**

```text
             Commerce Domain
                    |
       +------------+------------+
       |            |            |
       v            v            v
     Orders     Payments     Inventory
       |            |            |
     Order       Payment      Stock
     Model        Model       Model
```

Each context owns its model and exposes an integration contract.

### API Gateway

**Definition:** A gateway provides a common entry point for client requests to backend services.

**Responsibilities:**
- Routing
- Authentication
- Authorization
- Rate limiting
- Request transformation
- TLS termination
- Response aggregation
- Logging and tracing

**Risk:** A poorly designed gateway can become a bottleneck or single point of failure.

### Backend for Frontend (BFF)

A BFF provides an API tailored to a specific client type, such as web, mobile, or an IoT device.

**Benefits:**
- Client-specific response shapes
- Reduced unnecessary data transfer
- Independent frontend evolution

**Recall:** *Boundaries determine service ownership; gateways determine entry points.*

---

## 13.10 Service Communication and Messaging

### Synchronous Communication

A caller waits for a response.

**Examples:**
- REST over HTTP
- gRPC
- GraphQL
- Direct RPC

**Advantages:**
- Simple request-response model
- Immediate result
- Straightforward interaction flow

**Disadvantages:**
- Caller depends on service availability.
- Latency accumulates across call chains.
- Timeouts and retries complicate behavior.
- Cascading failures can occur.

### Asynchronous Communication

A sender publishes a message or event without requiring the receiver to process it immediately.

**Examples:**
- Kafka
- RabbitMQ
- NATS
- Redis Streams
- Cloud message queues

**Advantages:**
- Loose coupling
- Buffering
- Independent processing
- Better tolerance of temporary downstream outages

**Disadvantages:**
- Eventual consistency
- Duplicate delivery
- Message ordering challenges
- More complex debugging

### Messaging Models

**Point-to-point queue:**

A message is generally consumed by one competing consumer in a consumer group.

```text
Producer
   |
   v
 Queue
   |
   +------+
   |      |
   v      v
Worker A Worker B
```

**Publish-subscribe:**

A published event is delivered to multiple independent subscribers.

```text
          Publisher
              |
              v
           Topic
          /  |  \
         v   v   v
        A    B   C
```

### Message Delivery Semantics

| Delivery model | Meaning |
|---|---|
| At-most-once | A message is delivered zero or one time |
| At-least-once | A message is retried until acknowledged, possibly duplicated |
| Exactly-once processing | A defined effect is applied once within specified system boundaries |

**Important:** Exactly-once is not a universal end-to-end guarantee. Broker-level guarantees do not automatically cover external databases, payment gateways, or other side effects.

**Practical design:** Combine durable delivery, idempotent consumers, deduplication, and transactional state changes.

### Message Ordering

Ordering may be guaranteed:
- Globally
- Per topic
- Per partition
- Per key
- Per producer
- Per consumer session

For example, Kafka preserves order within a partition, not across all partitions of a topic.

**Partition key:** Messages with the same key are commonly routed to the same partition to preserve their relative order.

### Message Broker vs Event Log

| Message broker | Event log |
|---|---|
| Often focuses on delivery and routing | Focuses on durable ordered event history |
| Messages may be removed after acknowledgment | Events may be retained for replay |
| Queue-based consumption is common | Consumers track offsets |
| Examples: RabbitMQ, NATS | Example: Kafka |

Some systems support both queue and event-stream patterns.

### Backpressure

**Definition:** Backpressure is a mechanism for preventing producers from overwhelming consumers.

**Strategies:**
- Bounded queues
- Consumer flow control
- Rate limiting
- Batch processing
- Load shedding
- Demand signaling
- Adaptive concurrency

**Recall:** *Asynchronous communication decouples time, not responsibility.*

---

## 13.11 Event-Driven Architecture

### Event-Driven Fundamentals

**Definition:** Event-driven architecture (EDA) structures components around producing, publishing, consuming, and reacting to events.

**Event:** A record that something meaningful happened.

Examples:
- `OrderCreated`
- `PaymentAuthorized`
- `InventoryReserved`
- `DeviceConnected`
- `TransactionSettled`

**Basic flow:**

```text
     Producer Service
            |
            v
       Event Broker
            |
      +-----+-----+
      |     |     |
      v     v     v
    Order  Audit  Notification
    Worker Worker Worker
```

### Event vs Command

| Event | Command |
|---|---|
| Describes something that happened | Requests an action |
| Past-tense naming is common | Imperative naming is common |
| Usually published for interested consumers | Usually addressed to a responsible handler |
| Example: `PaymentAuthorized` | Example: `CapturePayment` |

### Event Sourcing

**Definition:** Event sourcing stores state changes as an append-only sequence of events. Current state is derived by replaying those events.

```text
       Event Stream
            |
      +-----+-----+
      |     |     |
      v     v     v
    E1     E2     E3
      \     |     /
       \    |    /
        v   v   v
       Current State
```

**Benefits:**
- Complete change history
- Auditability
- Replay
- Temporal analysis
- Multiple projections

**Challenges:**
- Event schema evolution
- Replay performance
- Event versioning
- Storage growth
- Privacy and deletion requirements
- Rebuilding projections

**Snapshots:** Periodically store derived state to reduce replay time.

### CQRS

**Command Query Responsibility Segregation:** Separates operations that change state from operations that read state.

```text
             Client
                |
          Application API
             /      \
            v        v
       Command     Query
        Model      Model
           |          |
           v          v
        Write DB   Read DB
           |
           v
        Events
           |
           v
      Read Model Update
```

**Benefits:**
- Read and write models can evolve independently.
- Read workloads can scale separately.
- Query models can be optimized for specific use cases.

**Costs:**
- Eventual consistency between models
- More infrastructure
- Projection rebuilding
- Additional operational complexity

### Change Data Capture (CDC)

**Definition:** CDC captures database changes and publishes them to downstream systems.

**Methods:**
- Database transaction log parsing
- Triggers
- Timestamp-based polling
- Native database change streams

**Uses:**
- Search indexing
- Data warehouse ingestion
- Cache invalidation
- Event distribution
- Data synchronization

### Event Schema Evolution

Events are contracts between producers and consumers.

**Strategies:**
- Add optional fields
- Avoid changing existing field meanings
- Use explicit schema versions
- Maintain backward compatibility
- Support controlled migration
- Validate events before publication

**Formats and schema systems:**
- JSON
- Protocol Buffers
- Avro
- Apache Thrift
- JSON Schema
- AsyncAPI

**Recall:** *Events describe facts; event sourcing stores facts; CQRS separates reads and writes.*

---

## 13.12 Distributed Storage and Databases

### Distributed Database Fundamentals

**Definition:** A distributed database stores data across multiple network-connected nodes while presenting a coordinated data-management system.

**Architectural goals:**
- Horizontal scalability
- Availability
- Durability
- Geographic distribution
- Query performance
- Consistency guarantees

### Distributed Database Categories

| Category | Examples | Characteristics |
|---|---|---|
| Distributed SQL | CockroachDB, YugabyteDB, TiDB | SQL with distributed transaction capabilities |
| Wide-column | Cassandra, ScyllaDB, HBase | Partitioned, high-throughput workloads |
| Document | MongoDB, Couchbase | Document-oriented data |
| Key-value | Redis, DynamoDB | Key-based access |
| Distributed graph | JanusGraph, NebulaGraph | Relationship-oriented queries |
| Distributed object storage | Ceph, MinIO | Object-based storage |
| Distributed file system | HDFS, CephFS | Distributed file access |

### Distributed SQL

Distributed SQL systems aim to provide relational database semantics while distributing data across nodes.

**Common features:**
- SQL interface
- Distributed transactions
- Replication
- Automatic partitioning
- Consensus-based metadata or data replication
- Fault recovery

**Challenges:**
- Cross-region transaction latency
- Distributed query planning
- Hot keys
- Rebalancing
- Coordination overhead

### Distributed Query Processing

A distributed query engine may:
1. Parse a query.
2. Build a logical plan.
3. Determine data locations.
4. Push computation closer to data.
5. Execute local operations.
6. Exchange intermediate results.
7. Aggregate results.

**Data locality:** Moving computation to data can be cheaper than moving large datasets over a network.

### Distributed Joins

Common strategies:
- Broadcast join
- Shuffle hash join
- Sort-merge join
- Co-located join

**Broadcast join:** Send a small dataset to multiple workers.

**Shuffle join:** Repartition datasets so matching keys are processed together.

**Cost factors:**
- Network transfer
- Serialization
- Memory consumption
- Skew
- Intermediate data volume

### Storage and Durability

**Replication factor:** Number of maintained copies of a partition or object.

**Erasure coding:** Splits data into fragments with redundancy, allowing reconstruction after some fragments are lost.

**Trade-off:**
- Replication is simple and fast but consumes more storage.
- Erasure coding can reduce storage overhead but adds computational and reconstruction costs.

### Distributed Caching

**Cache-aside:**
1. Application checks cache.
2. On miss, reads database.
3. Stores result in cache.
4. Returns result.

**Write-through:** Updates cache and backing store together according to the implementation's policy.

**Write-behind:** Updates cache first and asynchronously persists to the backing store.

**Cache challenges:**
- Cache invalidation
- Stale data
- Stampedes
- Hot keys
- Eviction
- Distributed cache consistency

**Cache stampede:** Many requests simultaneously regenerate the same missing or expired value.

**Mitigations:**
- Request coalescing
- Locking or single-flight
- Randomized expiration
- Stale-while-revalidate
- Prewarming

**Recall:** *Distributed storage is a placement, coordination, and recovery problem.*

---

## 13.13 Distributed Computing and Parallel Processing

### Distributed Computing

**Definition:** Distributed computing divides computation among multiple networked machines.

**Execution models:**
- Task parallelism
- Data parallelism
- Pipeline parallelism
- MapReduce
- Actor model
- Bulk synchronous parallelism
- Stream processing

### MapReduce

**Definition:** MapReduce is a programming model for processing large datasets across distributed workers.

**Phases:**

1. Input splitting
2. Map
3. Shuffle and sort
4. Reduce
5. Output

```text
             Input Data
                 |
              Split
                 |
          +------+------+ 
          |      |      |
          v      v      v
        Map 1  Map 2  Map 3
          |      |      |
          +------+------+ 
                 |
           Shuffle/Sort
                 |
          +------+------+ 
          |             |
          v             v
        Reduce 1      Reduce 2
          |             |
          +------+------+
                 |
               Output
```

**Example:** Word count.

Map:

```text
"cat dog cat"
    |
    v
(cat,1) (dog,1) (cat,1)
```

Shuffle:

```text
cat -> [1,1]
dog -> [1]
```

Reduce:

```text
cat -> 2
dog -> 1
```

**Strengths:**
- Distributed batch processing
- Fault recovery through task re-execution
- Data-parallel computation

**Limitations:**
- Disk-heavy intermediate stages in classic implementations
- Less suitable for low-latency interactive workloads
- Iterative algorithms can be expensive

### Apache Spark

**Definition:** Apache Spark is a distributed processing engine supporting batch, SQL, streaming, and machine-learning workloads.

**Core concepts:**
- Driver
- Executors
- Cluster manager
- Jobs
- Stages
- Tasks
- DataFrames
- RDDs
- Directed acyclic graph (DAG) execution

```text
             Spark Driver
                  |
           Cluster Manager
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Executor   Executor   Executor
       |          |          |
       v          v          v
    Partition  Partition  Partition
```

**RDD:** Resilient Distributed Dataset, an immutable distributed collection with lineage-based fault recovery.

**DataFrame:** Distributed tabular data with schema and query optimization.

### Distributed Stream Processing

**Definition:** Stream processing handles continuously arriving data rather than waiting for a complete batch.

**Concepts:**
- Event time
- Processing time
- Watermarks
- Windows
- Stateful operators
- Checkpointing
- Replay
- Late-arriving events

**Window types:**
- Tumbling
- Sliding
- Session

**Event time vs processing time:**

- Event time: When the event occurred.
- Processing time: When the system processed it.

**Watermark:** A mechanism for estimating when the system has received sufficiently complete event-time data to advance processing.

### Exactly-Once Stream Processing

Systems may provide exactly-once guarantees within defined boundaries through:
- Checkpointing
- Transactional sinks
- Idempotent writes
- Replay-safe processing
- Consistent source offsets

External side effects still require careful coordination.

**Recall:** *Distributed computation divides work; stream processing manages continuous events.*

---

## 13.14 Serverless, Edge, and Geo-Distributed Systems

### Serverless Computing

**Definition:** Serverless computing lets developers deploy functions or services without directly managing the underlying server fleet.

**Characteristics:**
- Managed infrastructure
- Automatic scaling
- Event-driven execution
- Usage-based billing
- Short-lived execution environments in many function platforms

**Architecture:**

```text
        HTTP / Event / Queue
                |
                v
          Function Trigger
                |
                v
          Serverless Runtime
                |
          +-----+-----+
          |           |
          v           v
       Database   External API
```

**Benefits:**
- Reduced infrastructure management
- Elastic execution
- Fast deployment
- Event integration

**Challenges:**
- Cold starts
- Execution limits
- Vendor lock-in
- Observability complexity
- State management
- Distributed transaction handling

### Edge Computing

**Definition:** Edge computing processes data near its source or users instead of sending everything to centralized cloud infrastructure.

**Architecture:**

```text
       Sensors / Devices
               |
               v
          Edge Gateway
               |
         Edge Processing
               |
       +-------+-------+
       |               |
       v               v
   Local Action    Cloud Platform
                       |
                       v
                Analytics / Storage
```

**Benefits:**
- Lower response latency
- Reduced bandwidth consumption
- Local autonomy
- Better operation during intermittent connectivity
- Data locality

**Challenges:**
- Physical security
- Distributed updates
- Resource constraints
- Device management
- Intermittent connectivity
- Data synchronization

### Fog Computing

Fog computing introduces intermediate processing and networking resources between edge devices and cloud infrastructure.

**Typical hierarchy:**

```text
       Cloud Data Center
               |
          Fog Layer
               |
        Edge Gateways
               |
         IoT Devices
```

### Geo-Distributed Systems

**Definition:** Geo-distributed systems operate across multiple geographic regions.

**Benefits:**
- Low-latency access
- Regional fault tolerance
- Disaster recovery
- Geographic data residency

**Challenges:**
- Inter-region latency
- Replication lag
- Conflicting updates
- Regulatory boundaries
- Regional failover
- Cross-region transaction coordination

**Deployment patterns:**
- Active-active
- Active-passive
- Read-local/write-global
- Regional sharding
- Multi-region quorum replication

### Disaster Recovery Concepts

| Metric | Meaning |
|---|---|
| RPO | Recovery Point Objective: acceptable data loss measured in time |
| RTO | Recovery Time Objective: acceptable restoration time |
| Failover | Switch to another operational environment |
| Failback | Return to the preferred environment |
| Backup | Recoverable copy of data |
| Replication | Continuous or periodic copying of state |

**Important:** Replication is not a substitute for backups. Replication can reproduce accidental deletion, corruption, or malicious changes.

**Recall:** *Edge reduces distance; geo-distribution reduces geographic dependency.*

---

## 13.15 Reliability Engineering and Resilience Patterns

### Availability

Availability is the proportion of time a service is operational and accessible according to its service definition.

\[
Availability=\frac{Uptime}{Uptime+Downtime}
\]

Common availability targets:

| Availability | Approximate annual downtime |
|---:|---:|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.56 minutes |
| 99.999% | 5.26 minutes |

These are illustrative calculations using a 365-day year.

### Reliability vs Availability

- **Reliability:** Probability that a system operates without failure over a period.
- **Availability:** Probability or proportion of time a system is usable.
- **Durability:** Probability that stored data remains intact.
- **Resilience:** Ability to withstand and recover from disruption.

### SLI, SLO, and SLA

**SLI — Service Level Indicator:** Measured reliability or performance metric.

Examples:
- Request success rate
- Latency percentile
- Availability
- Data freshness

**SLO — Service Level Objective:** Target for an SLI.

Example:

```text
99.9% of valid requests succeed over a rolling 30-day period.
```

**SLA — Service Level Agreement:** Contractual commitment with defined consequences or remedies.

### Error Budgets

An error budget is the acceptable unreliability implied by an SLO.

For a 99.9% availability objective:

\[
ErrorBudget=1-0.999=0.001
\]

The error budget helps balance feature delivery against reliability work.

### Circuit Breaker

**Purpose:** Stop repeated requests to an unhealthy dependency.

**States:**

| State | Behavior |
|---|---|
| Closed | Requests flow normally |
| Open | Requests fail fast |
| Half-open | Limited test requests determine recovery |

```text
          Closed
             |
       Failure threshold
             |
             v
           Open
             |
       Wait / Timeout
             |
             v
         Half-Open
          /      \
       Success   Failure
         |         |
         v         v
       Closed    Open
```

### Bulkhead Pattern

Separates resource pools so failure in one component does not consume all resources.

Examples:
- Separate thread pools
- Separate connection pools
- Per-tenant limits
- Independent queues

### Timeout Pattern

Every network call should have a bounded timeout.

Consider:
- Connection timeout
- TLS handshake timeout
- Request timeout
- Idle timeout
- Overall deadline

**Deadline propagation:** Pass the remaining time budget downstream rather than allowing each service to consume an independent full timeout.

### Load Shedding

Reject or defer low-priority work when the system approaches capacity.

**Strategies:**
- Priority queues
- Request quotas
- Admission control
- Rate limiting
- Graceful degradation

### Retry Storm

A retry storm occurs when many clients retry simultaneously during an outage, increasing load and worsening the failure.

**Mitigations:**
- Exponential backoff
- Jitter
- Retry budgets
- Circuit breakers
- Bounded queues
- Server-provided retry guidance

**Recall:** *Resilience is designed before failure, not after it.*

---

## 13.16 Observability and Distributed Tracing

### Observability Fundamentals

Distributed systems require visibility across multiple processes, hosts, services, and network boundaries.

Three primary observability signals:

1. Metrics
2. Logs
3. Traces

### Metrics

Numeric measurements over time.

Examples:
- CPU and memory usage
- Request rate
- Error rate
- Latency
- Queue depth
- Database connections
- Replication lag

**RED method:**
- Rate
- Errors
- Duration

**USE method:**
- Utilization
- Saturation
- Errors

### Logging

Logs record discrete events.

**Structured logging:**

```json
{
  "timestamp": "2026-12-21T10:00:00Z",
  "level": "INFO",
  "service": "payment-service",
  "event": "payment_authorized",
  "trace_id": "abc123",
  "request_id": "req456"
}
```

Useful fields:
- Timestamp
- Severity
- Service
- Environment
- Event
- Trace ID
- Request ID
- Correlation ID
- Outcome
- Error category

Do not log credentials, private keys, payment secrets, or unnecessary sensitive data.

### Distributed Tracing

**Definition:** Distributed tracing follows a request as it travels across multiple services.

**Core concepts:**
- Trace
- Span
- Parent span
- Child span
- Trace ID
- Span ID
- Context propagation

```text
Client Request
      |
      v
API Gateway
  Span A
      |
      v
Order Service
  Span B
      |
      v
Payment Service
  Span C
      |
      v
Database
  Span D
```

A trace links spans into a single request journey.

### Correlation IDs

A correlation ID links related events across services.

**Important distinction:**
- Trace ID identifies a distributed trace.
- Span ID identifies one operation within that trace.
- Request ID may identify an individual request.
- Business transaction ID identifies a domain-level operation.

### OpenTelemetry

OpenTelemetry provides vendor-neutral instrumentation and collection for traces, metrics, and logs.

**Components:**
- API
- SDK
- Instrumentation
- Collector
- Exporters
- Semantic conventions

### Sampling

Collecting every trace can be expensive.

**Sampling methods:**
- Head-based sampling
- Tail-based sampling
- Probability sampling
- Error-focused sampling

**Tail-based sampling:** Makes decisions after observing more of a trace, allowing retention of slow or failed requests.

### Distributed Debugging

Useful techniques:
- Correlation IDs
- Trace visualization
- Structured logs
- Distributed snapshots
- Reproducible test environments
- Dependency maps
- Request replay with sanitized data

**Recall:** *Metrics show symptoms; logs explain events; traces reveal journeys.*

---

## 13.17 Security in Distributed Systems

### Distributed Security Model

Distributed systems expand the security boundary because services communicate over networks and depend on multiple machines, identities, and administrative domains.

**Security objectives:**
- Confidentiality
- Integrity
- Availability
- Authentication
- Authorization
- Accountability
- Non-repudiation where applicable

### Threats

| Threat | Description |
|---|---|
| Man-in-the-middle | Intercepts or alters communication |
| Replay | Reuses previously valid messages |
| Spoofing | Impersonates a node or identity |
| Credential theft | Compromises service or user credentials |
| Service impersonation | Malicious endpoint pretends to be trusted |
| DDoS | Exhausts service resources |
| Supply-chain compromise | Malicious or vulnerable dependency |
| Lateral movement | Attacker moves between services |
| Data exfiltration | Unauthorized data extraction |
| Misconfiguration | Exposes services or weakens controls |

### Mutual TLS (mTLS)

TLS authenticates a server to a client in typical HTTPS usage.

Mutual TLS additionally requires client authentication using certificates.

```text
        Service A
            |
       TLS Handshake
            |
       Server Certificate
            |
       Client Certificate
            |
       Verify Both Identities
            |
        Encrypted Channel
```

**Uses:**
- Service-to-service authentication
- Internal APIs
- Zero-trust service communication
- Device identity

### Zero Trust

**Principle:** Never implicitly trust a user, device, or service solely because it is inside a network boundary.

**Core ideas:**
- Verify explicitly
- Apply least privilege
- Assume breach
- Continuously evaluate context
- Segment access
- Monitor activity

### Service Identity

A service identity is a cryptographically verifiable identity assigned to a workload or process.

**Mechanisms:**
- X.509 certificates
- SPIFFE identities
- Short-lived tokens
- Managed workload identities
- Hardware-backed device identities

### Secrets Management

Secrets include:
- API keys
- Passwords
- Database credentials
- Private keys
- Signing keys
- Encryption keys

Best practices:
- Avoid hardcoding secrets.
- Use dedicated secret stores.
- Rotate credentials.
- Restrict access.
- Use short-lived credentials where possible.
- Audit secret access.
- Separate development and production secrets.

### Network Segmentation

Divide systems into isolated security zones.

```text
                External Network
                       |
                    Firewall
                       |
                      DMZ
                       |
                 Internal Firewall
                       |
             +---------+---------+
             |                   |
         Application          Database
             Zone               Zone
```

### Distributed Auditability

A secure distributed system should preserve:
- Authenticated identities
- Request correlation
- Tamper-resistant audit records
- Time and ordering context
- Administrative actions
- Security policy decisions

**Recall:** *Every service is an identity and every network call is a trust decision.*

---

## 13.18 Distributed System Design and Architecture

### Architectural Trade-Offs

A distributed architecture must balance:

- Consistency
- Availability
- Latency
- Throughput
- Scalability
- Durability
- Operational complexity
- Cost
- Security
- Recoverability

No architecture optimizes all dimensions simultaneously.

### Failure Domain Design

A failure domain is a group of resources likely to fail together.

Examples:
- Process
- Host
- Rack
- Availability zone
- Region
- Cloud provider
- Administrative domain

**Design principle:** Distribute critical replicas across independent failure domains where practical.

### Active-Active Architecture

Multiple sites serve traffic simultaneously.

**Benefits:**
- Better resource utilization
- Regional performance
- Reduced dependency on one site

**Challenges:**
- Concurrent writes
- Conflict resolution
- Data replication
- Traffic steering
- Split-brain prevention

### Active-Passive Architecture

One site serves traffic while another remains ready for failover.

**Benefits:**
- Simpler write ownership
- Easier operational model

**Challenges:**
- Standby capacity
- Failover delay
- Replication lag
- Failback complexity

### High Availability Architecture

A highly available system avoids single points of failure through:
- Redundant services
- Redundant network paths
- Replicated storage
- Health checks
- Automated failover
- Independent failure domains
- Disaster recovery procedures

### Capacity Planning

Consider:
- Request rate
- Peak traffic
- Concurrent sessions
- Data growth
- Replication overhead
- Queue depth
- Network bandwidth
- CPU and memory
- Failover capacity

**N+1 redundancy:** System can tolerate the loss of one component while retaining required capacity, assuming the design and workload support it.

### Architecture Decision Records (ADRs)

An ADR documents a significant technical decision.

Typical sections:
- Context
- Decision
- Alternatives
- Consequences
- Risks
- Status

**Recall:** *Architecture is the deliberate placement of responsibilities and failure boundaries.*

---

## 13.19 Practical Distributed Systems Tooling

### Development and Local Simulation

| Tool | Purpose |
|---|---|
| Docker | Containerized service environments |
| Docker Compose | Multi-container local systems |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| Kind | Kubernetes in Docker |
| K3s | Lightweight Kubernetes |
| MinIO | S3-compatible object storage |
| LocalStack | Local cloud-service emulation |
| Testcontainers | Dependency containers for tests |
| Toxiproxy | Network fault simulation |
| Chaos Mesh | Kubernetes chaos experiments |
| Litmus | Chaos engineering |
| Jepsen | Distributed system correctness testing |
| etcd | Distributed key-value store and coordination |
| Consul | Service discovery and configuration |
| ZooKeeper | Coordination service |
| Prometheus | Metrics collection |
| Grafana | Monitoring and visualization |
| Jaeger | Distributed tracing |
| OpenTelemetry | Observability instrumentation |
| Kafka | Distributed event streaming |
| RabbitMQ | Message broker |
| NATS | Messaging and event distribution |
| Redis | In-memory data structures and coordination primitives |
| CockroachDB | Distributed SQL |
| Cassandra | Wide-column distributed database |
| ScyllaDB | High-performance wide-column database |
| PostgreSQL | Relational database for service-level persistence |

### Lab 1 — Build a Multi-Service Application

**Objective:** Understand service-to-service communication.

Create:
- API gateway
- User service
- Order service
- PostgreSQL database
- Message broker

Observe:
- Service discovery
- Internal DNS
- Network isolation
- Health checks
- Dependency failures

### Lab 2 — Simulate Network Failure

**Tools:** Docker Compose and Toxiproxy.

Experiments:
- Add latency.
- Introduce packet loss.
- Disconnect a service.
- Observe timeout behavior.
- Test retry and backoff.
- Measure recovery time.

**Learning outcome:** Understand partial failure and why local success does not guarantee distributed success.

### Lab 3 — Replication and Consistency

Use a database that supports replication.

Experiments:
- Write to a primary.
- Read from a replica.
- Observe replication lag.
- Compare synchronous and asynchronous behavior.
- Test behavior during failover.

Record:
- Write acknowledgment latency
- Replica lag
- Read freshness
- Data loss after failure

### Lab 4 — Leader Election and Consensus

**Tools:** etcd or a Raft-based demonstration implementation.

Experiments:
- Observe leader election.
- Stop the leader.
- Observe election timeout.
- Restore the failed node.
- Inspect log replication.
- Test quorum loss.

Do not assume a leader election implementation alone provides a complete distributed database.

### Lab 5 — Message-Driven Architecture

**Tools:** RabbitMQ, Kafka, or NATS.

Build:
- Producer
- Broker
- Consumer
- Dead-letter queue
- Retry mechanism

Test:
- Duplicate delivery
- Consumer crash
- Broker restart
- Message ordering
- Idempotent processing

### Lab 6 — Event Sourcing and CQRS

Build a simple order management system.

Commands:
- Create order
- Confirm order
- Cancel order

Events:
- `OrderCreated`
- `OrderConfirmed`
- `OrderCancelled`

Implement:
- Append-only event storage
- State reconstruction
- Read projection
- Projection rebuilding

### Lab 7 — Distributed Tracing

**Tools:** OpenTelemetry and Jaeger.

Build a request path:

```text
Client
  |
  v
Gateway
  |
  v
Order Service
  |
  v
Payment Service
  |
  v
Database
```

Capture:
- Trace ID
- Span ID
- Service latency
- Database latency
- Error propagation

### Lab 8 — Chaos Engineering

**Objective:** Test system behavior under controlled failures.

Experiments:
- Kill a service.
- Restart a database.
- Introduce network delay.
- Exhaust a worker pool.
- Disconnect a broker.
- Simulate zone failure in an isolated environment.

For each experiment, document:
1. Hypothesis
2. Expected behavior
3. Failure injection
4. Observed behavior
5. Recovery
6. Remediation

### Lab 9 — Distributed Locking

Use etcd, Consul, or a database-backed locking mechanism.

Implement:
- Lease or lock acquisition
- Ownership renewal
- Lock expiration
- Stale owner detection
- Fencing tokens

Test client pauses and network partitions.

### Lab 10 — Geo-Distributed Simulation

Use multiple isolated environments or simulated regions.

Investigate:
- Replication lag
- Regional failover
- Read locality
- Write conflicts
- Recovery objectives
- Data consistency

**Safety:** Run failure-injection and security experiments only in environments you own or are authorized to test.

---

## 13.20 Advanced Topics and Modern Frontiers

### Distributed Systems and AI

AI workloads increasingly depend on distributed infrastructure.

**Areas:**
- Distributed model training
- Parameter servers
- All-reduce communication
- Gradient synchronization
- Distributed inference
- Model serving
- Feature stores
- Vector databases
- GPU scheduling
- Model checkpointing

**Distributed training patterns:**

| Pattern | Description |
|---|---|
| Data parallelism | Replicas train on different data partitions |
| Model parallelism | Model layers or tensors are distributed |
| Pipeline parallelism | Model stages execute across devices |
| Federated learning | Participants train locally and share updates |
| Parameter server | Centralized or sharded parameter coordination |
| All-reduce | Workers aggregate updates collectively |

### Federated Systems

**Definition:** Independent systems or organizations cooperate without necessarily centralizing their data or administration.

Examples:
- Federated identity
- Federated learning
- Federated search
- Federated databases
- Federation protocols

**Challenges:**
- Trust relationships
- Identity mapping
- Policy differences
- Data governance
- Protocol compatibility

### Blockchain and Distributed Ledgers

A distributed ledger maintains replicated records across participating nodes.

**Core concepts:**
- Blocks
- Transactions
- Cryptographic hashes
- Digital signatures
- Consensus
- Validators
- Smart contracts
- Merkle trees

**Important distinction:** A blockchain is one category of distributed system, not a universal replacement for distributed databases or consensus-based coordination systems.

### Confidential Computing

Confidential computing uses hardware-supported trusted execution environments to protect data while it is being processed.

**Use cases:**
- Sensitive distributed analytics
- Confidential workloads
- Protected model inference
- Multi-party computation support

**Limitations:** Hardware trust, side channels, attestation, implementation defects, and operational assumptions remain relevant.

### Modern Frontiers

| Area | Direction |
|---|---|
| Geo-distributed SQL | Stronger transactional semantics across regions |
| CRDTs | More sophisticated collaborative and offline-first applications |
| Serverless | Event-driven and managed execution |
| Edge computing | Local autonomy and lower latency |
| eBPF | Programmable kernel networking and observability |
| Service mesh | Workload identity, traffic policy, and telemetry |
| WebAssembly | Portable sandboxed workloads |
| AI infrastructure | Distributed training and inference |
| Confidential computing | Protected processing across trust boundaries |
| Autonomous operations | Automated detection, diagnosis, and remediation |
| Decentralized systems | Coordination across independent participants |
| Quantum-safe transition | Migration toward post-quantum cryptographic algorithms |

**Recall:** *Distributed systems remain the foundation of cloud, AI, edge, and decentralized computing.*

---

## 13.21 Mastery Checklist

### Fundamentals
- [ ] Explain distributed systems and their goals.
- [ ] Identify partial failures and network partitions.
- [ ] Explain the fallacies of distributed computing.
- [ ] Distinguish clusters, grids, clouds, and edge systems.
- [ ] Explain CAP and PACELC.

### Data Management
- [ ] Compare leader-follower, multi-leader, and leaderless replication.
- [ ] Explain synchronous and asynchronous replication.
- [ ] Calculate read/write quorum conditions.
- [ ] Compare range, hash, directory, and consistent-hash partitioning.
- [ ] Explain rebalancing and hotspots.
- [ ] Describe replication conflict resolution.

### Consensus and Time
- [ ] Explain FLP impossibility.
- [ ] Describe Paxos roles and phases.
- [ ] Explain Raft election and log replication.
- [ ] Distinguish replication from consensus.
- [ ] Explain leader election and fencing.
- [ ] Compare Lamport clocks and vector clocks.
- [ ] Explain causality and concurrent events.
- [ ] Describe hybrid logical clocks.

### Reliability and Transactions
- [ ] Distinguish crash, omission, timing, and Byzantine failures.
- [ ] Explain failure detection and timeouts.
- [ ] Design bounded retries with exponential backoff and jitter.
- [ ] Explain idempotency and deduplication.
- [ ] Compare 2PC, 3PC, and sagas.
- [ ] Explain the transactional outbox.
- [ ] Describe compensation and idempotent consumers.

### Architecture and Messaging
- [ ] Compare monoliths and microservices.
- [ ] Explain bounded contexts.
- [ ] Describe API gateways and service meshes.
- [ ] Compare synchronous and asynchronous communication.
- [ ] Explain delivery semantics and message ordering.
- [ ] Distinguish events from commands.
- [ ] Explain event sourcing, CQRS, and CDC.

### Advanced Systems
- [ ] Explain distributed databases and query processing.
- [ ] Describe MapReduce and Spark.
- [ ] Explain distributed stream processing.
- [ ] Compare edge, fog, and cloud computing.
- [ ] Define RPO and RTO.
- [ ] Explain availability, SLOs, and error budgets.
- [ ] Understand distributed tracing and observability.
- [ ] Design service identity and distributed security controls.
- [ ] Build and test a multi-service application.
- [ ] Perform controlled chaos experiments.

---

## 13.22 Quick Revision

| Concept | Key idea |
|---|---|
| Distributed system | Many computers, one logical service |
| Partial failure | Some components fail while others continue |
| CAP | Partition forces a consistency–availability trade-off |
| PACELC | Partition: A/C; Else: L/C |
| Linearizability | Real-time ordered operations |
| Eventual consistency | Replicas converge eventually |
| Replication | Maintain multiple copies |
| Sharding | Divide data across nodes |
| Quorum | Required number of replica responses |
| Consensus | Agree on a value or ordered decisions |
| FLP | Deterministic consensus cannot guarantee termination under full asynchrony with a possible crash |
| Paxos | Proposer, acceptor, learner |
| Raft | Leader election and replicated log |
| Lamport clock | Logical event ordering |
| Vector clock | Causal history and concurrency detection |
| CRDT | Convergent replicated data type |
| Byzantine fault | Arbitrary or malicious node behavior |
| 2PC | Prepare, then commit or abort |
| Saga | Local transactions with compensating actions |
| Microservices | Independently deployable business services |
| Service mesh | Infrastructure for service communication |
| Message queue | Asynchronous work distribution |
| Event sourcing | Persist changes as an event history |
| CQRS | Separate command and query models |
| CDC | Capture database changes |
| MapReduce | Distributed map, shuffle, reduce |
| Edge computing | Process near data sources |
| RPO | Acceptable data-loss window |
| RTO | Acceptable recovery time |
| Circuit breaker | Stop calls to unhealthy dependencies |
| Bulkhead | Isolate resource failures |
| Idempotency | Repeated execution has the same effect |
| Distributed tracing | Follow requests across services |
| SLI | Measured reliability indicator |
| SLO | Reliability target |
| SLA | Contractual service commitment |

### Essential Equations

**Quorum intersection:**

\[
R+W>N
\]

**Write quorum intersection:**

$2W>N$

**Availability:**


$
A=\frac{Uptime}{Uptime+Downtime}
$


**Exponential backoff:**

$
D_n=\min(D_{max},D_{base}\times 2^n)
$

**Classical Byzantine node requirement:**

\[
N\geq 3f+1
\]

**CRDT merge properties:**

\[
a\sqcup b=b\sqcup a
\]

\[
(a\sqcup b)\sqcup c=a\sqcup(b\sqcup c)
\]

\[
a\sqcup a=a
\]

---

## 13.23 Transition to the Next Topic

**Next: 14 · DATABASES**

Distributed systems explain how independent machines coordinate, communicate, replicate state, and recover from failures. Database engineering builds on these foundations to organize, query, secure, and manage persistent data.

The next topic explores:

- Relational database theory
- SQL and relational algebra
- Database design and normalization
- Indexing and query optimization
- Transactions and isolation levels
- Storage engines and internals
- NoSQL database models
- Distributed databases
- Database security and administration
- Data warehousing and modern data platforms

**Core transition:** From coordinating distributed computation to designing and managing the data systems that support it.