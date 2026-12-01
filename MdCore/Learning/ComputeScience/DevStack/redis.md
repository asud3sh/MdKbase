# **Redis**

Key-value · Memory · Caching · Messaging · Streams

PostgreSQL is primarily your relational system of record. Redis will introduce another important dimension: fast access to in-memory data structures and coordination mechanisms.

**Covers:**

1. Redis architecture and internal execution model.
2. In-memory storage and object encoding.
3. Keys, values, and expiration.
4. Strings and numeric operations.
5. Lists, sets, sorted sets, and hashes.
6. Bitmaps, bitfields, HyperLogLog, and geospatial operations.
7. Streams and consumer groups.
8. Pub/Sub messaging.
9. Transactions and Lua scripting.
10. Atomic commands and concurrency.
11. Cache-aside, write-through, and write-behind patterns.
12. Cache invalidation and consistency.
13. Eviction policies and memory management.
14. Persistence: RDB and AOF.
15. Replication and high availability.
16. Redis Sentinel.
17. Redis Cluster and hash slots.
18. Distributed locks and coordination.
19. Rate limiting and request throttling.
20. Session storage and temporary state.
21. Security, ACLs, TLS, and network exposure.
22. Monitoring and performance.
23. Redis with Python, Rust, Django, and asynchronous services.
24. Practical payment-gateway, terminal-management, and IoT use cases.

The chapter will also distinguish Redis as a cache, as a temporary data store, and as a message/coordination infrastructure—three different roles that should not be confused.

## **5.1. Introduction to Redis**

**Redis** is an in-memory data-structure server. It stores data in memory and exposes operations over a network protocol, allowing applications to manipulate strings, hashes, lists, sets, sorted sets, streams, JSON documents, and other structures.

Redis is often described as a cache, but that is only one of its use cases. It can also provide:

- Fast application caching.
- Session and temporary-state storage.
- Distributed counters and rate limiting.
- Real-time leaderboards and rankings.
- Queues and event-processing workflows.
- Device presence and telemetry state.
- Pub/Sub messaging.
- Stream-based message processing.
- Coordination primitives such as short-lived leases.
- Approximate analytics and probabilistic data structures.

Redis offers configurable persistence and replication, but its durability and consistency model should not be confused with that of a traditional relational database. In particular, asynchronous replication and certain persistence configurations can allow recently acknowledged writes to be lost in failure scenarios.

### **Redis in a typical application architecture**

**Application services**

Python / Rust / Django / API services

**Redis**

Cache, counters, sessions, temporary state, streams

**PostgreSQL**

Relational records, constraints, transactions, durable business state

Redis accelerates access to selected data; PostgreSQL remains the authoritative store for durable business records.

For example, in a payment-switch architecture:

| Requirement                   | Suitable Redis use                                         |
| ----------------------------- | ---------------------------------------------------------- |
| Merchant configuration lookup | Cache a versioned configuration snapshot                   |
| Terminal online status        | Store status with a time-to-live                           |
| API rate limiting             | Atomic counters and expiry                                 |
| Session management            | Short-lived session records                                |
| Idempotency guard             | Temporarily coordinate request processing                  |
| Transaction history           | Usually PostgreSQL, not Redis alone                        |
| Notification processing       | Redis Streams where its delivery guarantees are sufficient |
| Payment ledger                | PostgreSQL or another transactional system of record       |

A useful architectural principle is:

> Use Redis to make access to data and coordination faster. Do not automatically make Redis the authoritative record of a financial event.

## **5.2. Redis architecture and execution model**

### **5.2.1. Client-server architecture**

Redis follows a client-server model.

The Redis server manages the in-memory dataset and executes commands. Applications connect through a Redis client library.

Common clients include:

- `redis-py` for Python.
- `redis-rs` / the `redis` crate for Rust.
- `node-redis` and `ioredis` for Node.js.
- `Jedis` and `Lettuce` for Java.
- `go-redis` for Go.

Redis clients communicate using RESP, the *Redis Serialization Protocol*. RESP encodes requests and responses, supports different data types, and allows clients and servers to exchange commands efficiently.

The application does not normally manipulate Redis memory directly. It sends commands such as:

```
SET merchant:1001:status ACTIVE
GET merchant:1001:status
HSET merchant:1001 name "Example Store" status ACTIVE
HGETALL merchant:1001
```

### **5.2.2. Redis is not simply a single-threaded application**

Redis is frequently described as single-threaded. This is an oversimplification.

A useful mental model is:

- Core command execution is predominantly performed by the main thread.
- Network I/O can use additional threads when configured.
- Persistence operations can use background processes and threads.
- Some cleanup and asynchronous operations also happen outside the main command-execution path.

The main implication is that a long-running command can delay other clients because it occupies the command-execution thread.

For example:

```
GET customer:1001
SET customer:1001 "active"
INCR merchant:1001:counter
```

These are generally inexpensive operations.

However, operations that process large collections may take substantially longer:

```
KEYS *
SUNION large:set:a large:set:b
SORT large:list
```

The complexity of an operation depends on the command and the size of the data involved. Redis publishes command complexity so that developers can understand the performance implications of their operations. Its latency documentation specifically identifies expensive commands and unnecessary keyspace scans as common causes of latency spikes.

### **5.2.3. Event loop and command execution**

A simplified command lifecycle:

1. A client establishes a TCP or Unix-domain socket connection.
2. Redis receives the command bytes.
3. The protocol parser identifies the command and its arguments.
4. Redis validates the command and performs the operation.
5. Redis prepares the response.
6. The response is sent back to the client.

For example:

```
SET terminal:VB90:001 status:online EX 60
```

Redis processes the request and stores the string with an expiration of 60 seconds.

### **5.2.4. In-memory data structures**

Redis data is primarily held in RAM, making access fast and avoiding the disk reads normally required for database queries.

However, an in-memory system is not free of operational concerns:

- RAM is limited and expensive relative to persistent storage.
- Every key and value has memory overhead.
- Expired keys consume memory until Redis removes them.
- Fragmentation can cause process memory to exceed the logical size of stored data.
- Persistence and replication can temporarily increase memory pressure.

Redis supports commands such as:

```
INFO memory
MEMORY USAGE terminal:VB90:001
MEMORY STATS
MEMORY DOCTOR
OBJECT ENCODING terminal:VB90:001
```

These help investigate memory allocation and object representation.

## **5.3. Redis data model**

The fundamental abstraction in Redis is the **key-value model**, but the value is not limited to a simple string.

A key identifies a Redis object, and the object can represent different data structures.

Redis Open Source documents strings, hashes, lists, sets, sorted sets, streams, JSON, geospatial indexes, probabilistic data structures, vector sets, and other types. The exact available features depend on the Redis version and deployment.

### **5.3.1. Keyspace**

A Redis database contains a keyspace: a collection of named keys.

Examples:

```
user:1001
merchant:2001
merchant:2001:config
terminal:VB90:001:status
session:8fa23a
payment:request:idem-123
```

Redis keys are binary-safe strings, but readable naming conventions make administration and debugging easier.

A key has:

- A name.
- A value and its associated data type.
- Optional expiration metadata.
- Internal object metadata.

Redis supports multiple logical databases in standalone deployments, usually selected by database number. However, Redis Cluster supports only database `0`; application-level key namespaces are generally preferable to relying on multiple logical databases for service isolation.

### **5.3.2. Key naming conventions**

Use predictable names.

Recommended patterns:

```
<domain>:<entity>:<identifier>:<attribute>
```

Examples:

```
merchant:1001:profile
merchant:1001:terminal:VB90-001
terminal:VB90-001:presence
payment:txn:TXN-100001:status
session:USER-1001
ratelimit:merchant:1001:api
```

A consistent namespace provides several benefits:

- Makes key ownership understandable.
- Reduces accidental collisions.
- Simplifies debugging.
- Helps apply ACL key patterns.
- Makes it easier to inspect subsets of the keyspace.
- Supports predictable expiration and eviction strategies.

Avoid unstructured keys such as:

```
data1
temp
test
key
value
```

Do not put sensitive information such as card numbers, PIN data, authentication secrets, or cryptographic keys into key names.

# **5.4. Redis data types and command reference**

This is the most important part of day-to-day Redis development. Redis is valuable because it provides data structures with native, server-side operations rather than requiring every operation to retrieve and reconstruct an entire object in application memory.

## **5.4.1. Strings**

Redis strings are binary-safe byte sequences. They can represent text, serialized JSON, counters, encoded data, or binary values.

Common commands:

| Command   | Purpose                                |
| --------- | -------------------------------------- |
| `SET`     | Set a value                            |
| `GET`     | Retrieve a value                       |
| `MSET`    | Set multiple key-value pairs           |
| `MGET`    | Retrieve multiple values               |
| `SETNX`   | Set only when key does not exist       |
| `INCR`    | Increment integer                      |
| `DECR`    | Decrement integer                      |
| `INCRBY`  | Increment by a specified amount        |
| `APPEND`  | Append to an existing string           |
| `STRLEN`  | Get string length                      |
| `EXPIRE`  | Set expiration in seconds              |
| `PEXPIRE` | Set expiration in milliseconds         |
| `TTL`     | Get remaining lifetime in seconds      |
| `PTTL`    | Get remaining lifetime in milliseconds |

### **Basic operations**

```
SET user:1001:name "Sudesh"
GET user:1001:name
```

Set a value with an expiry:

```
SET session:abc123 "authenticated" EX 1800
TTL session:abc123
```

Set only if the key does not already exist:

```
SET request:unique-001 "processing" NX EX 60
```

Increment a counter:

```
INCR merchant:1001:transaction-count
INCRBY merchant:1001:transaction-count 5
```

### **Why native counters matter**

A common but unsafe application pattern is:

1. Read a counter.
2. Increment its value in application code.
3. Write the new value.

Two concurrent requests may read the same initial value and overwrite one another.

Redis handles the increment atomically:

```
INCR merchant:1001:transaction-count
```

The individual command is executed as one operation by Redis.

**Important:** Atomicity of a Redis counter does not automatically make it a durable financial ledger. Use a transactional system of record for financial totals and audit records.

## **5.4.2. Hashes**

Hashes store field-value pairs under one key.

They are useful for representing structured objects without serializing the entire object into a string.

Example:

```
HSET merchant:1001 \
    name "Example Store" \
    status "ACTIVE" \
    city "Kathmandu" \
    currency "NPR"
```

Retrieve all fields:

```
HGETALL merchant:1001
```

Retrieve individual fields:

```
HGET merchant:1001 name
HGET merchant:1001 status
```

Update fields:

```
HSET merchant:1001 status "SUSPENDED"
```

Increment a numeric field:

```
HINCRBY merchant:1001 transaction_count 1
```

Check whether a field exists:

```
HEXISTS merchant:1001 status
```

Delete a field:

```
HDEL merchant:1001 city
```

Iterate through fields:

```
HSCAN merchant:1001 0
```

### **When to use hashes**

Hashes are useful for:

- User profile summaries.
- Merchant configuration snapshots.
- Device metadata.
- Session attributes.
- Lightweight counters associated with an entity.
- Application objects that are frequently updated field by field.

Example terminal status:

```
HSET terminal:VB90-001 \
    merchant_id 1001 \
    model VB90 \
    status ONLINE \
    firmware 2.4.1 \
    last_seen 1795681200

HGETALL terminal:VB90-001
```

A hash is not a substitute for a relational model when you need foreign keys, complex joins, relational constraints, or multi-table transactions.

## **5.4.3. Lists**

Redis lists are ordered sequences of values.

They are useful for queues, bounded histories, recent activity, and stack-like operations.

Common commands:

| Command  | Purpose                    |
| -------- | -------------------------- |
| `LPUSH`  | Insert at the left         |
| `RPUSH`  | Insert at the right        |
| `LPOP`   | Remove from the left       |
| `RPOP`   | Remove from the right      |
| `LLEN`   | Get list length            |
| `LRANGE` | Retrieve a range           |
| `LINDEX` | Retrieve by index          |
| `LREM`   | Remove matching elements   |
| `LTRIM`  | Keep a specified range     |
| `BLPOP`  | Blocking pop from left     |
| `BRPOP`  | Blocking pop from right    |
| `LMOVE`  | Move an item between lists |

Example:

```
LPUSH notifications:pending "notification-001"
LPUSH notifications:pending "notification-002"

LRANGE notifications:pending 0 -1
```

A worker can block until an item becomes available:

```
BRPOP notifications:pending 30
```

This is useful for simple queue workflows.

### **A simple queue pattern**

Producer:

```
LPUSH jobs:pending "job-001"
LPUSH jobs:pending "job-002"
```

Consumer:

```
BRPOP jobs:pending 0
```

However, a normal pop removes the item immediately. If the worker crashes after popping but before processing, the job may be lost.

For more reliable processing, consider:

- Moving jobs into a processing list using an atomic move operation.
- Maintaining a recovery mechanism for abandoned jobs.
- Using Redis Streams and consumer groups.
- Using a dedicated message broker when stronger operational guarantees are required.

## **5.4.4. Sets**

Redis sets are unordered collections of unique members.

They are useful for membership checks, deduplication, and set operations.

Common commands:

```
SADD merchant:1001:terminals VB90-001 VB90-002 VB90-003

SMEMBERS merchant:1001:terminals

SISMEMBER merchant:1001:terminals VB90-001

SREM merchant:1001:terminals VB90-003

SCARD merchant:1001:terminals
```

Set operations:

```
SINTER group:branch-a group:branch-b
SUNION group:branch-a group:branch-b
SDIFF group:branch-a group:branch-b
```

Possible use cases:

- Terminals registered to a merchant.
- Unique identifiers seen during a processing window.
- Users participating in an active session.
- Device membership in a group.
- Temporary deduplication of event identifiers.

For large collections, prefer incremental iteration with `SSCAN` rather than retrieving every member at once.

## **5.4.5. Sorted sets**

A sorted set stores unique members, each associated with a numeric score.

Members are ordered by score. This makes sorted sets useful for ranking, scheduling, and time-based indexes.

Example:

```
ZADD leaderboard 1200 user:1001
ZADD leaderboard 1500 user:1002
ZADD leaderboard 900 user:1003
```

Retrieve all users in descending score order:

```
ZREVRANGE leaderboard 0 -1 WITHSCORES
```

Retrieve a user's rank:

```
ZREVRANK leaderboard user:1001
```

Increment a score:

```
ZINCRBY leaderboard 100 user:1001
```

Retrieve entries by score:

```
ZRANGEBYSCORE leaderboard 1000 2000
```

Remove the lowest-ranked member:

```
ZPOPMIN leaderboard
```

### **Practical applications**

**Transaction-processing priority queue**

```
ZADD jobs:scheduled 1795681500 job:1001
ZADD jobs:scheduled 1795681800 job:1002
```

The score can represent the scheduled Unix timestamp.

A worker can query jobs whose scheduled time is due.

**Recent device activity**

A sorted set can index terminal identifiers by last-seen timestamp:

```
ZADD terminals:last-seen 1795681200 VB90-001
ZADD terminals:last-seen 1795681250 VB90-002
```

Retrieve recently active devices:

```
ZRANGE terminals:last-seen 0 -1 WITHSCORES
```

Use an appropriate score range and ranking order for the actual query.

## **5.4.6. Streams**

Redis Streams are append-oriented data structures designed for event records and message-processing workflows.

A stream entry contains:

- A unique ID.
- One or more field-value pairs.

Example:

```
XADD payment:events * \
    event_id TXN-100001 \
    merchant_id 1001 \
    status APPROVED \
    amount 2500 \
    currency NPR
```

The `*` tells Redis to generate the stream entry ID.

Read records:

```
XRANGE payment:events - +
```

Read records after a given ID:

```
XREAD COUNT 10 STREAMS payment:events 0
```

Read new records:

```
XREAD BLOCK 5000 STREAMS payment:events $
```

### **Consumer groups**

Consumer groups allow several workers to divide processing of a stream.

Create a group:

```
XGROUP CREATE payment:events payment-workers $ MKSTREAM
```

Read as a consumer:

```
XREADGROUP GROUP payment-workers worker-1 \
    COUNT 10 BLOCK 5000 \
    STREAMS payment:events >
```

Acknowledge processed messages:

```
XACK payment:events payment-workers 1795681200000-0
```

Inspect pending messages:

```
XPENDING payment:events payment-workers
```

Claim messages left unprocessed by another consumer:

```
XAUTOCLAIM payment:events payment-workers \
    worker-recovery 60000 0-0 COUNT 100
```

Redis Streams maintain a Pending Entries List (PEL) for entries delivered to a consumer group but not yet acknowledged. This supports recovery when a consumer fails during processing.

### **A practical stream-processing lifecycle**

**Producer**

XADD payment:events

**Redis Stream**

Event records and consumer-group state

**Worker 1**

XREADGROUP

**Worker 2**

XREADGROUP

**Acknowledge successful processing**

XACK

A robust consumer should:

1. Read messages using `XREADGROUP`.
2. Validate the payload.
3. Process the event.
4. Ensure processing is idempotent.
5. Acknowledge only after successful completion.
6. Monitor pending messages.
7. Reclaim messages from failed consumers.
8. Handle poison messages and repeated failures.
9. Trim streams according to a deliberate retention policy.

### **Delivery semantics**

Do not treat stream acknowledgements as proof that a business operation has happened exactly once.

A worker can successfully perform an operation and crash before issuing `XACK`. The message may then be processed again.

The practical design is therefore:

- Expect at-least-once-style processing where retries and reclamation are used.
- Make consumers idempotent.
- Track event identifiers.
- Handle duplicate delivery.
- Separate successful business processing from message acknowledgement.

Redis 8.2 introduced additional commands for managing stream deletion and acknowledgement across multiple consumer groups. The current documentation also describes idempotent stream message production from Redis 8.6. These features are version-dependent; verify compatibility with your deployed server and clients before relying on them.

## **5.4.7. Pub/Sub**

Redis Pub/Sub provides real-time publish-subscribe messaging.

Publisher:

```
PUBLISH terminal:notifications \
    '{"terminal":"VB90-001","message":"Payment successful"}'
```

Subscriber:

```
SUBSCRIBE terminal:notifications
```

Pattern subscription:

```
PSUBSCRIBE terminal:*
```

### **Pub/Sub characteristics**

- A publisher sends a message to a channel.
- Connected subscribers receive the message.
- Subscribers do not need to know one another.
- Messages are not retained for offline subscribers.
- Pub/Sub does not provide consumer-group acknowledgement or message replay.

Therefore:

| Requirement                                     | Pub/Sub suitability |
| ----------------------------------------------- | ------------------- |
| Live status update                              | Good                |
| Ephemeral UI refresh                            | Good                |
| Real-time notification to connected subscribers | Good                |
| Durable notification history                    | Not suitable alone  |
| Retry after consumer failure                    | Not suitable alone  |
| Consumer acknowledgements                       | Not supported       |
| Replay missed events                            | Not supported       |

For notifications that must be processed later, consider Redis Streams or a dedicated durable messaging platform.

## **5.4.8. Bitmaps and bitfields**

Redis bitmaps use string values as bit arrays. They support efficient operations on large collections of binary flags.

Example:

```
SETBIT user:activity:2026-11-26 1001 1
GETBIT user:activity:2026-11-26 1001
BITCOUNT user:activity:2026-11-26
```

Potential applications:

- Daily activity flags.
- Feature participation tracking.
- Simple binary states.
- Large-scale membership indicators.

Bitfields support operations on integer values stored in strings.

They can represent compact counters and small integer fields, but bit offsets and signedness must be handled carefully.

## **5.4.9. HyperLogLog**

HyperLogLog is a probabilistic data structure used to estimate the number of distinct elements in a collection.

Example:

```
PFADD visits:today user:1001 user:1002 user:1003
PFADD visits:today user:1001 user:1004

PFCOUNT visits:today
```

Merge several HyperLogLog structures:

```
PFMERGE visits:combined visits:branch-a visits:branch-b
```

Use it when approximate unique counts are acceptable, such as:

- Unique visitors.
- Distinct devices.
- Approximate daily active users.
- Approximate unique events.

Do not use it for an exact financial count, compliance report, or reconciliation calculation.

## **5.4.10. Geospatial data**

Redis geospatial commands store locations and support distance and nearby-location queries.

Example:

```
GEOADD terminals:locations \
    85.3240 27.7172 VB90-001

GEOADD terminals:locations \
    85.3000 27.7000 VB90-002
```

Search near a location:

```
GEOSEARCH terminals:locations \
    FROMLONLAT 85.3240 27.7172 \
    BYRADIUS 5 km \
    WITHDIST
```

Potential uses:

- Finding nearby terminals.
- Locating service technicians.
- Finding nearby merchant locations.
- Device proximity queries.

Do not treat Redis geospatial commands as a full GIS system. For complex spatial analysis, spatial indexes, and geographic relationships, PostgreSQL with PostGIS may be more appropriate.

## **5.4.11. JSON**

Redis JSON supports structured JSON documents and path-based access.

Example:

```
JSON.SET merchant:1001 $ \
'{
  "name": "Example Store",
  "status": "ACTIVE",
  "location": {
    "city": "Kathmandu",
    "country": "Nepal"
  }
}'
```

Retrieve the document:

```
JSON.GET merchant:1001 $
```

Update a nested field:

```
JSON.SET merchant:1001 $.status '"SUSPENDED"'
```

Retrieve a nested value:

```
JSON.GET merchant:1001 $.location.city
```

Redis JSON is useful when an application needs to update or retrieve portions of a JSON document without serializing and replacing the whole value in application code.

Redis Open Source 8 includes JSON as part of its integrated data type capabilities.


## **5.4.12. Other advanced data structures**

Redis also documents several specialized structures.

| Structure        | Primary purpose                                   |
| ---------------- | ------------------------------------------------- |
| Bloom filter     | Approximate membership testing                    |
| Cuckoo filter    | Probabilistic membership with deletion support    |
| Count-Min Sketch | Approximate frequency estimation                  |
| Top-K            | Approximate top-K frequent elements               |
| t-digest         | Approximate percentile and quantile estimation    |
| Vector sets      | Vector-oriented storage and similarity operations |
| Time series      | Time-indexed measurements and aggregation         |

These structures are especially useful for analytics, telemetry, and large-scale approximate computation.

Redis Open Source 8 incorporates several capabilities previously distributed through separate Redis modules. Exact feature availability and command behavior should be checked against the version deployed.


# **5.5. Expiration and time-to-live**

Redis supports expiration at key level.

For example:

```
SET session:abc123 "authenticated" EX 1800
```

The key expires after 1,800 seconds.

Other expiration commands:

```
EXPIRE session:abc123 1800
PEXPIRE session:abc123 1800000

EXPIREAT session:abc123 1795683000
PEXPIREAT session:abc123 1795683000000

TTL session:abc123
PTTL session:abc123
PERSIST session:abc123
```

### **5.5.1. Expiration semantics**

Redis uses two complementary mechanisms:

**Lazy expiration:** Redis checks whether a key has expired when it is accessed.

**Active expiration:** Redis periodically samples keys to identify and remove expired entries.

An expired key is logically unavailable even if its physical memory has not yet been reclaimed.

### **5.5.2. TTL design guidelines**

Different data types require different lifetimes.

| Data type                    | Example TTL                       |
| ---------------------------- | --------------------------------- |
| Authentication session       | Based on session policy           |
| Terminal presence            | Short, refreshed by heartbeat     |
| Merchant configuration cache | Minutes to hours                  |
| API rate-limit counter       | Rate-limit window                 |
| Temporary idempotency record | Business-defined retention window |
| Short-lived lock             | Lease duration                    |
| Recent UI data               | Minutes                           |

Do not set the same TTL for every kind of application data.

### **5.5.3. Avoid immortal temporary keys**

A common mistake is setting a temporary value without an expiry:

```
SET temporary:request:1001 processing
```

That key may remain indefinitely.

For temporary state, prefer an expiry in the original write:

```
SET temporary:request:1001 processing EX 300
```

Setting the value and expiry together also avoids an application crash between two separate commands.

# **5.6. Memory management and eviction policies**

Redis uses RAM as its primary data store. Memory planning is therefore a core operational responsibility.

## **5.6.1. Maximum memory**

Redis supports a memory limit through:

```
maxmemory 4gb
```

The exact value must be calculated from the host's actual RAM and the complete workload—not just the expected logical size of application values.

Remember to account for:

- Key metadata.
- Object encoding overhead.
- Connection buffers.
- Replication buffers.
- Persistence buffers.
- Background fork copy-on-write overhead.
- Operating system memory requirements.
- Memory fragmentation.

Do not allocate all physical RAM to the Redis dataset.

## **5.6.2. Eviction policies**

When the configured maximum is reached, Redis follows the selected eviction policy.

| Policy            | Behavior                                                  |
| ----------------- | --------------------------------------------------------- |
| `noeviction`      | Rejects writes that require additional memory             |
| `allkeys-lru`     | Evicts least recently used keys                           |
| `allkeys-lfu`     | Evicts least frequently used keys                         |
| `allkeys-random`  | Evicts arbitrary keys                                     |
| `volatile-lru`    | Evicts least recently used keys that have TTLs            |
| `volatile-lfu`    | Evicts least frequently used keys that have TTLs          |
| `volatile-random` | Evicts random keys that have TTLs                         |
| `volatile-ttl`    | Evicts keys with the shortest remaining TTL               |
| `allkeys-lrm`     | Evicts least recently modified keys                       |
| `volatile-lrm`    | Applies least-recently-modified eviction to expiring keys |

The available policies and their exact behavior should be verified against the Redis version in use.

### **5.6.3. LRU and LFU**

**Least Recently Used (LRU)** favors retaining keys that have been accessed recently.

**Least Frequently Used (LFU)** favors retaining keys that are accessed frequently.

Example:

Suppose a Redis cache contains:

| Key        | Access pattern                |
| ---------- | ----------------------------- |
| Merchant A | 1,000 reads per hour          |
| Merchant B | 20 reads per hour             |
| Merchant C | 1 read per hour               |
| Merchant D | Not accessed for several days |

An LFU strategy may favor retaining Merchant A because it is accessed repeatedly.

An LRU strategy may favor retaining whichever key has been accessed most recently.

Redis uses approximations for these policies rather than maintaining a perfect global ordering of every key.

### **5.6.4. Selecting an eviction policy**

For a cache-only Redis deployment:

```
maxmemory 4gb
maxmemory-policy allkeys-lfu
```

For a deployment where all existing keys must remain until explicitly expired or removed:

```
maxmemory 4gb
maxmemory-policy noeviction
```

However, `noeviction` can cause write failures when memory is exhausted. The application must recognize and handle those errors.

**Important:** Do not mix critical state and disposable cache data in one Redis instance with an eviction policy that could remove critical state. Separate workloads when their retention and failure requirements differ.

# **5.7. Atomic operations, transactions, and scripting**

Redis provides several mechanisms for coordinating operations.

## **5.7.1. Single-command atomicity**

Individual Redis commands are atomic.

For example:

```
INCR merchant:1001:counter
```

Two concurrent clients can increment the same counter without the lost-update problem caused by a client-side read-modify-write sequence.

However, a series of commands is not automatically atomic.

Consider:

```
GET account:1001:balance
DECRBY account:1001:balance 500
```

Another client could modify the balance between these two commands.

For multi-step updates, use a transaction, script, or another suitable coordination strategy.

## **5.7.2. Redis transactions**

The transaction commands are:

- `MULTI`
- `EXEC`
- `DISCARD`
- `WATCH`

Example:

```
MULTI

SET order:1001:status PROCESSING
HINCRBY merchant:1001:order_count 1
SET order:1001:updated_at 1795681200

EXEC
```

Redis executes the queued commands sequentially as one isolated operation. Other clients' commands do not interleave within the execution of that transaction.

### **Optimistic locking with WATCH**

`WATCH` allows an application to detect whether a key has changed before a transaction is executed.

Example:

```
WATCH account:1001:balance

GET account:1001:balance

MULTI
DECRBY account:1001:balance 500
EXEC
```

If the watched key changes before `EXEC`, Redis aborts the transaction.

The application can then retry the operation.

### **Important transaction limitation**

Redis transactions do not provide conventional SQL-style rollback semantics.

For example, if one queued command produces a runtime error during `EXEC`, the remaining commands in the transaction are not automatically rolled back as a group.

Therefore:

- Validate values before queuing commands.
- Design operations to handle individual command errors.
- Avoid assuming SQL-style rollback.
- Keep transaction logic bounded and predictable.

## **5.7.3. Pipelining**

Pipelining sends multiple commands to Redis in one network round trip.

Without pipelining:

```
Client -> Redis: SET key1 value1
Redis -> Client: OK

Client -> Redis: SET key2 value2
Redis -> Client: OK

Client -> Redis: SET key3 value3
Redis -> Client: OK
```

With pipelining:

```
Client -> Redis:
    SET key1 value1
    SET key2 value2
    SET key3 value3

Redis -> Client:
    OK
    OK
    OK
```

Pipelining reduces network round trips and improves throughput. Redis client documentation distinguishes pipelining from transactions: a pipeline batches communication, while a transaction provides isolation for a group of commands.

## **5.7.4. Lua scripting**

Redis supports server-side Lua scripting.

Scripts are useful when an operation requires:

- Several reads and writes.
- Conditional updates.
- Atomic checks and modifications.
- Reduced network round trips.

Example: atomically increment a rate-limit counter and apply the expiry when the counter is first created.

```lua
local count = redis.call("INCR", KEYS[1])

if count == 1 then
    redis.call("PEXPIRE", KEYS[1], ARGV[1])
end

return count
```

Call it with:

```
EVAL "
local count = redis.call('INCR', KEYS[1])
if count == 1 then
    redis.call('PEXPIRE', KEYS[1], ARGV[1])
end
return count
" 1 ratelimit:merchant:1001 60000
```

The key and expiry duration are provided separately.

Redis guarantees atomic script execution: while the script runs, other server activities are blocked. This is powerful, but scripts must be short and bounded. An expensive script can delay every other client.


## **5.7.5. Redis Functions**

Redis Functions provide a more persistent and manageable server-side programmability model than ad hoc `EVAL` scripts.

They are available from Redis 7.0 onward.

Conceptually:

- Lua scripts are uploaded and executed by clients.
- Functions are deployed to Redis as named, server-managed functions.
- Functions can be called by name.
- Function libraries can be versioned and deployed as part of an application release process.

Use functions when server-side operations need to be organized and deployed consistently across environments.

Do not use server-side scripting as a place to move large application workflows. Redis should perform small, data-local operations, not become an unbounded business-logic execution engine.

# **5.8. Caching architecture and patterns**

Caching is one of Redis's most common uses.

The objective is to reduce repeated computation and database access.

## **5.8.1. Cache-aside**

Cache-aside is often the simplest and most widely applicable approach.

Process:

1. Application requests data from Redis.
2. If found, return the cached value.
3. If not found, query PostgreSQL.
4. Store the result in Redis.
5. Return the result.

**Application requests merchant configuration**

**Redis lookup**

**Cache hit**

Return cached value

**Cache miss**

Read PostgreSQL, update Redis, return value

Python example:

```py
import jsonimport rediscache = redis.Redis.from_url(    "redis://localhost:6379/0",    decode_responses=True,)def get_merchant_config(merchant_id: int, db):    key = f"merchant:{merchant_id}:config"    cached = cache.get(key)    if cached is not None:        return json.loads(cached)    merchant = db.get_merchant_config(merchant_id)    if merchant is None:        return None    cache.set(        key,        json.dumps(merchant),        ex=300,    )    return merchant
```

In real applications, add:

- Database and cache timeouts.
- Exception handling.
- Appropriate serialization.
- Cache invalidation.
- Negative-cache handling where useful.
- Metrics for cache hits and misses.

## **5.8.2. Write-through**

In write-through caching, application writes update the database and cache as part of a coordinated write path.

Conceptually:

```
Application
    |
    +--> Database
    |
    +--> Cache update
```

The difficult part is coordinating the two stores. They do not participate in one shared transaction by default.

Do not assume the database write and cache write are atomic together.

## **5.8.3. Write-behind**

Write-behind caching allows the application to write to the cache first and persist to the database asynchronously.

This can be useful for high-volume non-critical telemetry, but creates additional failure modes:

- Redis failure before persistence.
- Worker failure.
- Delayed persistence.
- Duplicate processing.
- Ordering problems.
- Backlog growth.

For financial records, do not make a volatile cache the only place an acknowledged transaction exists.

## **5.8.4. Cache invalidation**

A cache can become stale when the underlying database changes.

A simple approach is deletion after the database transaction commits:

```
db.update_merchant(merchant_id, new_data)cache.delete(f"merchant:{merchant_id}:config")
```

The next read repopulates the cache.

However, failure can occur after the database commit but before the cache deletion.

For stronger reliability, consider:

- Transactional outbox events.
- Versioned cache keys.
- Short TTLs as a safety net.
- Explicit cache refresh jobs.
- Event-driven invalidation.
- Read-your-writes behavior where required.

### **Cache stampede**

A cache stampede happens when many requests simultaneously encounter an expired or missing key and all query the database.

Mitigation approaches:

- Use a short-lived refresh lock.
- Use request coalescing.
- Refresh popular data before expiry.
- Apply TTL jitter.
- Serve a stale value while a background refresh occurs.
- Limit concurrent database fallback requests.

### **Negative caching**

Sometimes a database lookup returns no record.

Repeatedly querying for a nonexistent record can be expensive.

A short-lived negative cache can help:

```
SET merchant:999999:not-found 1 EX 30
```

Use this carefully because records may be created after the negative result is cached.

# **5.9. Rate limiting**

Redis is a good fit for distributed rate limiting because its counter operations are atomic and can be shared among application instances.

## **5.9.1. Fixed-window counter**

A simple rate limit can use `INCR` and `EXPIRE`.

```
INCR ratelimit:merchant:1001
EXPIRE ratelimit:merchant:1001 60
```

This requires care: if an application executes the increment and expiry separately, a failure between those operations can leave an unbounded counter. The Lua script in Section 5.7 avoids that gap.

### **Fixed-window limitations**

A fixed window can allow bursts around window boundaries.

Suppose a client is allowed 100 requests per minute. It could make 100 requests just before the minute changes and another 100 immediately after.

This may create 200 requests in a very short period.

## **5.9.2. Sliding-window log**

A sliding-window log stores request timestamps in a sorted set.

Example conceptual key:

```
ratelimit:merchant:1001:requests
```

Each request adds a timestamped member and removes entries outside the active window.

This gives more precise rolling-window behavior but requires storing individual request records, which increases memory and processing costs.

## **5.9.3. Token bucket**

A token bucket maintains:

- Current token count.
- Refill rate.
- Maximum token capacity.
- Last refill timestamp.

A request consumes a token if one is available.

The model supports controlled bursts while enforcing a long-term average rate.

A Lua script can calculate and update the state atomically.

### **Rate-limit key design**

Choose the identity that should be limited:

```
ratelimit:ip:203.0.113.10
ratelimit:user:1001
ratelimit:merchant:2001
ratelimit:terminal:VB90-001
ratelimit:api:merchant:2001:transaction
```

Do not trust a client-supplied identity without authenticating it.

# **5.10. Distributed locks and coordination**

Redis can be used to implement short-lived distributed leases.

A basic lock uses `SET` with `NX` and `PX`:

```
SET lock:merchant:1001:reconciliation \
    "unique-owner-token" NX PX 30000
```

This succeeds only when the key does not already exist.

### **5.10.1. Why use a unique token?**

Suppose Worker A acquires the lock, then pauses for longer than the lock duration.

Worker B acquires the expired lock.

If Worker A later resumes and executes a simple `DEL`, it may delete Worker B's lock.

To prevent this, only the current owner should be able to release the lock.

Use a comparison-and-delete script:

```
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end

return 0
```

The owner token should be unique for each acquisition.

### **5.10.2. A lock is not a complete concurrency solution**

A lease can expire while the original worker is still performing its operation.

Therefore, for critical workflows, consider:

- Fencing tokens.
- Database constraints.
- Transactional updates.
- Optimistic concurrency control.
- A durable coordination mechanism.

A fencing token is a monotonically increasing value associated with each lock acquisition. The protected resource rejects operations carrying a token older than the most recently accepted token.

This addresses a key weakness of simple time-limited locks: an old worker may resume after losing its lease.

### **5.10.3. Redlock considerations**

Redis has a documented distributed locking approach known as Redlock.

Distributed locking assumptions matter: network delays, process pauses, clock behavior, and failover characteristics can affect correctness.

Do not treat Redlock or a single Redis lock as a universal distributed consensus mechanism. For a high-value financial workflow, prefer database-enforced correctness or a coordination system designed for the actual consistency requirements.

# **5.11. Persistence and durability**

Redis is primarily in-memory, but it provides several persistence options.

The three main choices are:

1. RDB snapshots.
2. Append Only File (AOF).
3. No persistence.

RDB and AOF can also be enabled together.


## **5.11.1. RDB snapshots**

RDB persistence periodically creates a point-in-time snapshot of the dataset.

Typical configuration:

```
save 900 1
save 300 10
save 60 10000
```

These example rules request a snapshot when the corresponding time and write conditions are satisfied.

Redis also supports manual background snapshot creation:

```
BGSAVE
```

Advantages:

- Compact snapshot files.
- Useful for backups.
- Often faster startup than replaying a long AOF history.
- Suitable for point-in-time recovery.

Disadvantages:

- Changes after the last snapshot can be lost.
- Creating snapshots may cause `fork()` overhead.
- Copy-on-write can increase memory consumption while the background save is running.

RDB is useful for backups, but its interval-based nature means it does not by itself guarantee that every recent write survives a crash.

## **5.11.2. Append Only File**

AOF records write operations so Redis can reconstruct the dataset by replaying them during startup.

Enable it:

```
appendonly yes
```

Common fsync policies:

```
appendfsync always
```

```
appendfsync everysec
```

```
appendfsync no
```

| Policy     | Characteristics                                             |
| ---------- | ----------------------------------------------------------- |
| `always`   | Stronger write-to-disk frequency; typically greater latency |
| `everysec` | Common compromise between performance and durability        |
| `no`       | Lets the operating system decide when to flush              |

With `everysec`, recent acknowledged data may still be lost in certain crash or power-loss scenarios.

### **AOF rewrite**

An AOF file can grow over time. Redis supports background rewrite operations to reduce the amount of history required to reconstruct the current dataset.

```
BGREWRITEAOF
```

Redis 7 introduced a multipart AOF organization using a base file, incremental files, and a manifest. This changed how AOF backups should be managed compared with older single-file deployments.


## **5.11.3. Which persistence strategy should be selected?**

| Requirement                       | Possible approach                                                    |
| --------------------------------- | -------------------------------------------------------------------- |
| Disposable cache                  | No persistence, depending on recovery expectations                   |
| Recoverable application cache     | RDB                                                                  |
| More recent write recovery        | AOF with an appropriate fsync policy                                 |
| More comprehensive Redis recovery | RDB + AOF                                                            |
| Financial ledger                  | Use a transactional durable system of record rather than Redis alone |

For important datasets, enable backups, verify backup integrity, and regularly test restoration.

A file existing on disk is not proof that it can be restored successfully.

## **5.11.4. Backup and restoration**

Useful commands:

```
redis-cli BGSAVE
redis-cli INFO persistence
```

Validate that background persistence completed successfully.

A backup plan should consider:

- Backup frequency.
- Retention duration.
- Encryption.
- Off-host storage.
- Backup consistency.
- Restoration procedure.
- Recovery time objective (RTO).
- Recovery point objective (RPO).

Do not run a production restoration procedure against the live instance without a controlled recovery plan.

# **5.12. Replication**

Redis supports primary-replica replication.

A primary accepts writes and propagates changes to replicas.

```
          Application
               |
               v
           Primary
          /       \
         v         v
     Replica A  Replica B
```

Replication can support:

- High availability.
- Read scaling.
- Replica-based maintenance.
- Data redundancy.

Redis uses asynchronous replication by default.

When a replica reconnects, it may perform partial synchronization if the missing history is still available. Otherwise, it may need a full synchronization involving a dataset transfer.


### **5.12.1. Read scaling**

An application can direct selected read operations to replicas.

However, because replication is asynchronous, a replica may not immediately contain the latest write.

This introduces possible stale reads.

For example:

```
1. Application writes status = APPROVED to primary.
2. Application immediately reads from a replica.
3. Replica has not yet received the update.
4. Application sees an older status.
```

For operations that must read their own writes, use the primary or implement a suitable consistency strategy.

### **5.12.2. WAIT command**

Redis provides `WAIT` to request acknowledgement from replicas for previous writes.

Conceptually:

```
SET payment:status:TXN-100001 APPROVED
WAIT 1 1000
```

This requests an acknowledgement from at least one replica within the specified timeout.

However, `WAIT` does not convert Redis into a strongly consistent CP database. Acknowledged writes can still be lost in some failover and persistence scenarios.


# **5.13. Redis Sentinel**

Redis Sentinel provides monitoring and automatic failover for non-clustered Redis primary-replica deployments.

Its main responsibilities include:

- Monitoring Redis instances.
- Detecting failure.
- Coordinating failover.
- Promoting a replica.
- Providing configuration information to Sentinel-aware clients.

A simplified arrangement:

**Redis Primary**

**Replica A**

**Replica B**

Sentinel processes

Sentinel 1

Sentinel 2

Sentinel 3

### **5.13.1. Quorum**

Sentinel uses a quorum-based failure detection and leader election process.

For example, with five Sentinel processes:

- A quorum of two may be configured for detecting that a primary is down.
- A majority of three Sentinel processes is still required to authorize failover.

A quorum setting should not be mistaken for the number of processes required to complete failover.


### **5.13.2. Sentinel versus replication**

Replication alone copies data.

Sentinel adds failure detection and automated failover.

### **5.13.3. Sentinel versus Cluster**

| Feature                    | Sentinel       | Redis Cluster |
| -------------------------- | -------------- | ------------- |
| Primary-replica failover   | Yes            | Yes           |
| Automatic failover         | Yes            | Yes           |
| Data sharding              | No             | Yes           |
| Multiple primary shards    | No             | Yes           |
| Cluster-aware client       | Sentinel-aware | Cluster-aware |
| Logical database selection | Supported      | Only DB 0     |

Use Sentinel when you need high availability for a primary-replica dataset without Redis-native sharding.

# **5.14. Redis Cluster**

Redis Cluster distributes data across multiple primary nodes.

It is useful when one Redis instance cannot provide the required combination of memory capacity, throughput, or availability.

## **5.14.1. Hash slots**

Redis Cluster divides the keyspace into **16,384 hash slots**.

Each key is mapped to a slot using CRC16-based hashing:

\\[ \text{slot} = \operatorname{CRC16}(\text{key}) \bmod 16384 \\]

Each primary node manages a subset of the slots. Replicas can provide redundancy for primary nodes.


## **5.14.2. Hash tags**

A hash tag forces related keys to use the same slot.

Example:

```
merchant:{1001}:profile
merchant:{1001}:terminals
merchant:{1001}:transactions
```

The text inside `{}` determines the hash input.

This can be useful when a multi-key operation must access related keys within one cluster slot.

However, it can also concentrate data on particular slots if the tag is chosen poorly.

## **5.14.3. Redirection**

Redis Cluster clients need to understand two important redirections:

- `MOVED`: the slot belongs to another node; update the slot mapping.
- `ASK`: temporarily direct this operation to another node during migration.

Cluster-aware clients maintain or refresh slot mappings to send requests to the appropriate nodes.

## **5.14.4. Multi-key operations**

Multi-key operations in Redis Cluster have constraints.

For many such commands, all involved keys must map to the same slot.

For example, this works conceptually when both keys share the same hash tag:

```
MGET merchant:{1001}:profile merchant:{1001}:status
```

These key names are not guaranteed to map to the same slot:

```
MGET merchant:1001:profile merchant:2001:profile
```

The application must consider these constraints when designing keys and transactions.

## **5.14.5. When should you use Cluster?**

Use Redis Cluster when:

- A single Redis instance cannot accommodate the dataset.
- Throughput needs to be distributed across multiple primaries.
- The application can operate within the cluster's multi-key constraints.
- Your Redis client supports cluster redirections.
- Your team can operate and monitor a distributed Redis deployment.

Avoid adopting Cluster merely because the application has multiple service instances. A properly sized standalone Redis deployment with Sentinel may be simpler to operate.

# **5.15. Redis security**

Redis should be treated as an internal infrastructure service, not as a publicly exposed database endpoint.

## **5.15.1. Network isolation**

Recommended principles:

- Bind Redis to the required private interfaces.
- Use network firewalls or security groups.
- Restrict access to known application networks.
- Avoid public exposure.
- Separate environments.
- Use TLS for untrusted or otherwise exposed network paths.

Redis's security documentation emphasizes that authentication alone is not a substitute for network security. In particular, the `AUTH` exchange is not encrypted unless the connection itself uses TLS. Redis supports TLS for client connections and replication links.


## **5.15.2. Authentication**

A Redis client can authenticate using:

```
AUTH username password
```

Use a long, randomly generated secret managed through an appropriate secret-management system.

Do not place passwords directly in source code.

## **5.15.3. Access Control Lists (ACLs)**

Redis ACLs allow administrators to create users with restricted permissions.

Example:

```
ACL SETUSER app-user on >strong-random-password \
    ~merchant:* \
    +get +set +hget +hset +expire
```

This is an illustrative policy, not a complete production ACL.

The objective is to limit:

- Which keys a user may access.
- Which commands a user may execute.
- Which command categories are available.

A service that only needs to read merchant configuration should not receive unrestricted administrative permissions.

Useful commands:

```
ACL LIST
ACL USERS
ACL GETUSER app-user
ACL LOG
```

## **5.15.4. TLS**

A TLS-enabled Redis deployment can protect traffic against network eavesdropping and unauthorized interception.

The application should validate the server certificate rather than accepting an arbitrary certificate.

Use TLS where Redis traffic crosses network boundaries that are not fully trusted.

## **5.15.5. Dangerous commands**

Restrict administrative operations such as:

```
FLUSHALL
FLUSHDB
CONFIG
SHUTDOWN
DEBUG
```

The correct approach is to use ACLs and carefully controlled administrative identities.

Do not rely only on command renaming as the long-term security boundary; Redis documents that approach as deprecated in favor of ACL restrictions.

## **5.15.6. Security checklist**

- Redis is not publicly exposed.
- Firewall rules restrict client access.
- Authentication is enabled where required.
- ACL users have least privilege.
- TLS is used where appropriate.
- Credentials are stored outside source code.
- Production and development instances are separated.
- Dangerous commands are restricted.
- Backups are protected.
- Access is logged and monitored.
- Redis does not store unnecessary sensitive data.
- Security updates are applied through a controlled release process.

# **5.16. Observability and monitoring**

A production Redis deployment needs monitoring for availability, latency, memory, connections, persistence, replication, and application-level behavior.

## **5.16.1. INFO**

The `INFO` command provides categorized operational statistics.

```
INFO server
INFO clients
INFO memory
INFO stats
INFO persistence
INFO replication
INFO keyspace
INFO commandstats
```

Important metrics include:

| Metric                      | Meaning                                                      |
| --------------------------- | ------------------------------------------------------------ |
| `used_memory`               | Memory allocated for Redis data and internal structures      |
| `used_memory_peak`          | Peak memory usage                                            |
| `used_memory_rss`           | Resident set size                                            |
| `connected_clients`         | Current client connections                                   |
| `blocked_clients`           | Clients blocked on operations                                |
| `instantaneous_ops_per_sec` | Current command throughput                                   |
| `keyspace_hits`             | Cache hits                                                   |
| `keyspace_misses`           | Cache misses                                                 |
| `evicted_keys`              | Number of evicted keys                                       |
| `expired_keys`              | Number of expired keys                                       |
| `master_link_status`        | Replica's connection status to its primary, where applicable |

### **Cache hit ratio**

A simple hit-ratio calculation is:

$[ \text{Hit Ratio} = \frac{\text{Hits}}{\text{Hits}+\text{Misses}} \times 100 ]$

For example, 900 hits and 100 misses produce a 90% hit ratio.

The hit ratio alone does not determine whether the cache is effective. Also measure latency, database load, memory usage, and business impact.

## **5.16.2. SLOWLOG**

Slow Log records commands that exceed a configured execution-time threshold.

```
SLOWLOG LEN
SLOWLOG GET 20
SLOWLOG RESET
```

Use it to identify:

- Unexpectedly expensive commands.
- Large collection operations.
- Commands operating on unbounded datasets.
- Problematic scripts.
- Application code that performs repeated expensive work.

## **5.16.3. LATENCY**

Redis includes latency monitoring tools.

```
LATENCY LATEST
LATENCY HISTORY command
LATENCY DOCTOR
LATENCY RESET
```

Latency monitoring can be enabled using a threshold:

```
CONFIG SET latency-monitor-threshold 100
```

The threshold is expressed in milliseconds in this example.

Redis's latency tooling records events that cross the configured threshold and can provide diagnostics for spikes.

## **5.16.4. Other useful commands**

```
CLIENT LIST
CLIENT INFO
MEMORY STATS
MEMORY DOCTOR
COMMAND STATS
ROLE
```

Use `MONITOR` cautiously. It can expose command traffic and impose significant overhead, making it unsuitable as an always-on production monitoring mechanism.

## **5.16.5. Monitoring stack**

A common monitoring architecture uses:

**Redis instances**

**Redis Exporter**

Exposes metrics

**Prometheus**

Collects and stores time-series metrics

**Grafana**

Dashboards and operational visibility

Important monitoring categories:

- Availability and uptime.
- Memory and fragmentation.
- Cache hit/miss ratio.
- Command throughput.
- Command latency.
- Evictions and expirations.
- Client connections.
- Persistence status.
- Replication lag.
- Stream pending entries.
- Failover events.

# **5.17. Python integration**

For Python applications, the primary Redis client is **redis-py**, which provides both synchronous and asynchronous APIs, connection pooling, pipelines, transactions, Pub/Sub, and Redis Cluster support.

## **5.17.1. Installation**

```bash
pip install redis
```

Optional faster response parsing:

```bash
pip install hiredis
```

## **5.17.2. Synchronous connection**

```py
import redisclient = redis.Redis(    host="localhost",    port=6379,    db=0,    decode_responses=True,    socket_connect_timeout=1.0,    socket_timeout=1.0,    health_check_interval=30,)client.set("application:status", "running", ex=60)status = client.get("application:status")print(status)
```

For deployed environments, prefer a connection URL and secrets provided through the runtime environment.

## **5.17.3. Connection pooling**

A reusable connection pool avoids creating a new TCP connection for each operation.

```py
import redispool = redis.ConnectionPool.from_url(    "redis://localhost:6379/0",    decode_responses=True,    max_connections=50,    socket_connect_timeout=1.0,    socket_timeout=1.0,    health_check_interval=30,)client = redis.Redis(connection_pool=pool)client.set("terminal:VB90-001:status", "ONLINE", ex=60)
```

Do not increase the connection limit without considering:

- Application instance count.
- Total expected connections.
- Redis `maxclients`.
- Connection behavior of each worker.
- Other clients sharing the Redis deployment.

## **5.17.4. Cache-aside example**

```py
import jsonimport rediscache = redis.Redis(    host="localhost",    port=6379,    decode_responses=True,)def get_terminal_status(terminal_id: str, repository):    key = f"terminal:{terminal_id}:status"    try:        cached = cache.get(key)        if cached is not None:            return json.loads(cached)    except redis.RedisError:        # Log the cache failure.        # Decide whether database fallback is safe.        pass    record = repository.get_terminal_status(terminal_id)    if record is None:        return None    try:        cache.set(            key,            json.dumps(record),            ex=60,        )    except redis.RedisError:        # A cache-write failure should not invalidate
```

In production, distinguish between:

- Cache unavailable.
- Cache key absent.
- Cache value invalid.
- Database unavailable.
- Database record absent.

A cache outage should not automatically become a database outage due to uncontrolled fallback traffic.

## **5.17.5. Pipelines**

```py
with client.pipeline() as pipe:    pipe.set("merchant:1001:status", "ACTIVE")    pipe.set("merchant:1001:country", "NP")    pipe.expire("merchant:1001:status", 300)    results = pipe.execute()
```

Redis-py's pipeline can batch commands and can also execute transactional behavior by default. Use `transaction=False` when the desired behavior is pipelining without a Redis transaction.


## **5.17.6. Async Redis**

For asyncio-based applications:

```py
import asyncioimport redis.asyncio as redisasync def main():    client = redis.Redis.from_url(        "redis://localhost:6379/0",        decode_responses=True,        socket_connect_timeout=1.0,        socket_timeout=1.0,    )    try:        await client.set(            "terminal:VB90-001:status",            "ONLINE",            ex=60,        )        status = await client.get(            "terminal:VB90-001:status"        )        print(status)    finally:        await client.aclose()asyncio.run(main())
```

The `redis.asyncio` API mirrors much of the synchronous client API, with awaited operations. It is suitable for I/O-bound asyncio workloads.


## **5.17.7. Django integration**

Django can use Redis for:

- Cache backend.
- Session storage.
- Rate limiting.
- Temporary workflow state.
- Application coordination.

Common package:

```bash
pip install django-redis
```

Illustrative settings:

```
CACHES = {    "default": {        "BACKEND": "django_redis.cache.RedisCache",        "LOCATION": "redis://127.0.0.1:6379/1",        "OPTIONS": {            "CLIENT_CLASS": "django_redis.client.DefaultClient",        },        "TIMEOUT": 300,    }}
```

Use the Django cache abstraction where portability matters. Use direct Redis commands when you need specific Redis data structures or semantics.

Do not use Redis sessions as the sole permanent record of important user actions.

# **5.18. Rust integration**

The `redis` Rust crate provides Redis client functionality, including asynchronous connections. Its async API supports Tokio through the `tokio-comp` feature. `ConnectionManager` provides a reconnecting wrapper around a multiplexed asynchronous connection.

## **5.18.1. Dependencies**

A representative `Cargo.toml`:

```toml
[dependencies]
redis = {
    version = "1.7",
    features = ["tokio-comp", "connection-manager"]
}

tokio = {
    version = "1",
    features = ["macros", "rt-multi-thread"]
}
```

Pin and test exact dependency versions in your application. Confirm feature compatibility before upgrading.

## **5.18.2. Basic async connection**

```rs
use redis::{
    AsyncCommands,
    aio::ConnectionManager,
};

#[tokio::main]
async fn main() -> redis::RedisResult<()> {
    let client = redis::Client::open(
        "redis://127.0.0.1:6379/0"
    )?;

    let mut connection =
        ConnectionManager::new(client).await?;

    let _: () = connection
        .set_ex(
            "terminal:VB90-001:status",
            "ONLINE",
            60,
        )
        .await?;

    let status: Option<String> = connection
        .get("terminal:VB90-001:status")
        .await?;

    println!("Terminal status: {status:?}");

    Ok(())
}
```

For production, retrieve the connection configuration from a secret manager or environment-based configuration rather than hard-coding credentials.

## **5.18.3. Redis and Tokio**

A common architecture:

```
Tokio application
    |
    +-- API handlers
    |
    +-- Background workers
    |
    +-- Redis connection manager
    |
    +-- PostgreSQL connection pool
```

Design considerations:

- Use asynchronous Redis operations in async request handlers.
- Do not block Tokio runtime worker threads with synchronous Redis calls.
- Set connection and operation timeouts.
- Handle reconnects and transient failures.
- Limit concurrent operations.
- Use pipelines for suitable batches.
- Make retryable operations idempotent.
- Avoid unbounded task creation.

## **5.18.4. Executing a stream command**

A Redis Streams write can be issued through the command interface:

```rs
use redis::AsyncCommands;
use redis::aio::ConnectionManager;

async fn publish_event(
    connection: &mut ConnectionManager,
    event_id: &str,
    merchant_id: &str,
) -> redis::RedisResult<String> {
    let id: String = redis::cmd("XADD")
        .arg("payment:events")
        .arg("*")
        .arg("event_id")
        .arg(event_id)
        .arg("merchant_id")
        .arg(merchant_id)
        .query_async(connection)
        .await?;

    Ok(id)
}
```

The use of `redis::cmd` is useful when a command is not exposed through a convenient high-level method or when you want direct control over the Redis command arguments.

# **5.19. Redis in a payment and IoT platform**

Redis should be introduced into a payment architecture according to specific workload requirements.

The following design separates transient state from durable business records.

**POS / SoftPOS / Bank / IoT terminals**

**API Gateway / Payment Switch**

Authentication, routing, validation, business processing

**Redis**

Cache, presence, counters, rate limits, short-lived coordination

**PostgreSQL**

Transactions, merchant records, durable state, audit history

**Outbox relay / messaging workers**

Publish committed business events to downstream systems

**MQTT / notification / analytics consumers**

## **5.19.1. Merchant configuration cache**

PostgreSQL stores the authoritative merchant configuration.

Redis stores a versioned snapshot:

```
HSET merchant:1001:config \
    version 12 \
    status ACTIVE \
    currency NPR \
    route ACQUIRER-A

EXPIRE merchant:1001:config 300
```

When the configuration changes:

1. Commit the change to PostgreSQL.
2. Publish or record a configuration-change event.
3. Invalidate or update the Redis snapshot.
4. Ensure downstream consumers handle event duplication and delayed delivery.
5. Use a version number to detect stale configuration.

## **5.19.2. Terminal presence**

A terminal can refresh its status using a heartbeat.

```
SET terminal:VB90-001:presence ONLINE EX 90
```

Every heartbeat refreshes the expiry.

The monitoring service can interpret a missing key as potentially offline.

Do not interpret key expiry as proof of a terminal malfunction. Network delay, application restarts, and temporary connectivity issues can produce the same observation.

## **5.19.3. API idempotency**

Redis can be used as a fast coordination layer for duplicate request detection:

```
SET idem:merchant:1001:request-abc processing NX EX 300
```

However, the durable idempotency guarantee should be tied to the authoritative transaction database.

A robust design typically includes:

- A unique idempotency key.
- A database uniqueness constraint.
- A durable record of the request and result.
- A defined in-progress state.
- A retry policy.
- A response-replay policy.
- Safe handling of concurrent duplicate requests.

Redis can reduce contention and provide fast feedback, but a Redis key should not be the only record that an important payment request has been processed.

## **5.19.4. Notifications**

For a bank-to-terminal notification workflow:

1. A bank sends a transaction notification to the FEWA API.
2. The API authenticates and validates the request.
3. The application identifies the destination terminal or terminals.
4. The business event is recorded durably.
5. A worker publishes the notification to MQTT.
6. The terminal receives the notification and produces the appropriate voice output.

Redis may hold:

- Terminal presence.
- Short-lived notification delivery state.
- Temporary deduplication keys.
- Rate-limit counters.
- Cached terminal subscription metadata.

Redis Streams may be used for notification work where their persistence, retention, replication, and recovery properties meet the required service guarantees.

For important business events, a PostgreSQL transactional outbox is a strong way to ensure that the event record is committed alongside the database transaction. A worker then publishes it to the chosen messaging system.

## **5.19.5. Data that should not be casually placed in Redis**

Avoid using Redis as a convenient dumping ground for:

- Full cardholder data.
- Sensitive authentication data.
- PIN blocks.
- Cryptographic keys.
- Unnecessary credentials.
- Complete payment payloads with sensitive fields.
- Long-term audit records.

Apply data minimization, access controls, retention rules, and encryption requirements to any sensitive material that must be handled by the application.

# **5.20. Redis versus PostgreSQL**

Redis and PostgreSQL solve different problems.

| Characteristic      | Redis                               | PostgreSQL                              |
| ------------------- | ----------------------------------- | --------------------------------------- |
| Primary model       | In-memory data structures           | Relational database                     |
| Query model         | Key and data-structure commands     | SQL                                     |
| Joins               | Not a relational join engine        | Native joins                            |
| Constraints         | Application and command-level logic | Relational constraints                  |
| Transactions        | Redis transaction model             | ACID transactions                       |
| Persistence         | Configurable                        | Durable database storage                |
| Replication         | Generally asynchronous by default   | Multiple replication modes              |
| Data expiration     | Native TTL                          | Usually application-managed             |
| Caching             | Excellent fit                       | Usually not used as a cache replacement |
| Complex reporting   | Limited                             | Strong SQL capabilities                 |
| High-speed counters | Excellent fit                       | Supported, with different tradeoffs     |
| Financial ledger    | Not a default choice                | Appropriate when correctly designed     |

### **Recommended division of responsibility**

**PostgreSQL:**

- Merchant records.
- Customer records.
- Payment transactions.
- Transaction history.
- Reconciliation records.
- Settlement records.
- Audit history.
- Durable idempotency records.
- Financial balances and ledger entries.

**Redis:**

- Cache.
- Sessions.
- Rate limits.
- Temporary coordination.
- Terminal presence.
- Short-lived lookup results.
- Non-authoritative counters.
- Selected event-processing workloads.

# **5.21. Deployment and production operations**

## **5.21.1. Standalone deployment**

A single Redis instance can be appropriate for development or a small, non-critical cache.

Advantages:

- Easy to configure.
- Straightforward debugging.
- Low operational complexity.

Disadvantages:

- Single point of failure.
- Limited horizontal scaling.
- Requires a recovery plan.

## **5.21.2. Sentinel deployment**

Use a primary and replicas monitored by multiple Sentinel processes where automated failover is required without sharding.

## **5.21.3. Cluster deployment**

Use Redis Cluster when horizontal distribution of the dataset and throughput is required.

It adds operational complexity and requires cluster-aware clients.

## **5.21.4. Container deployment**

A basic development container can be started using:

```bash
docker run -d \
    --name redis-dev \
    -p 6379:6379 \
    redis:8
```

This is only a development example. Do not expose an unsecured Redis container as a production service.

For production containers, plan:

- Pinned image versions and controlled upgrades.
- Persistent storage where persistence is required.
- Memory limits with enough headroom for fork and copy-on-write overhead.
- Network isolation.
- Authentication and ACLs.
- Health checks.
- Backup and restore procedures.
- Monitoring and alerting.
- Controlled shutdown behavior.

## **5.21.5. Linux operational considerations**

Redis performance depends on operating-system and hardware characteristics.

Pay attention to:

- Memory capacity.
- Memory overcommit behavior.
- Transparent Huge Pages settings.
- Disk latency for persistence.
- Network latency.
- NUMA placement.
- CPU scheduling.
- File descriptors.
- Network backlog.
- Container memory limits.

Redis's latency documentation discusses system-induced latency, `fork()` overhead, transparent huge pages, and the effects of slow commands.

## **5.21.6. Backup and recovery drills**

A production Redis deployment should have a written procedure for:

1. Identifying the failure.
2. Determining whether the dataset can be recovered from a replica.
3. Determining whether persistence data is usable.
4. Restoring the intended dataset.
5. Validating key counts and critical application state.
6. Reconnecting clients.
7. Checking for stale or duplicated downstream work.
8. Recording the recovery outcome.

A successful process restart is not equivalent to a successful disaster-recovery test.

# **5.22. Redis licensing and ecosystem considerations**

Redis licensing has changed across major versions. This matters when selecting a server distribution for commercial deployment.

According to Redis's current licensing overview:

| Version family                  | Redis server licensing    |
| ------------------------------- | ------------------------- |
| Redis Open Source up to 7.2     | BSD 3-Clause              |
| Redis Community Edition 7.4.x   | RSALv2 or SSPLv1          |
| Redis Open Source 8.x and later | RSALv2, SSPLv1, or AGPLv3 |

Redis 8's integrated capabilities—including RedisJSON, RediSearch, RedisTimeSeries, and RedisBloom—are subject to the Redis 8 licensing model. RSALv2 is source-available but is not an OSI-approved open-source license; AGPLv3 is OSI-approved.

Before selecting a Redis version or offering Redis as part of a managed product:

- Review the exact license option.
- Review hosting and managed-service restrictions.
- Check whether modifications or redistribution are involved.
- Review obligations for network-accessible services.
- Have commercial licensing reviewed where appropriate.

Also evaluate **Valkey**, an open-source Redis-compatible project, when distribution licensing, ecosystem independence, or deployment policy is important. Compatibility should be tested rather than assumed to be perfect.

# **5.23. Professional Redis best practices**

## **Data modeling**

- Choose a Redis data type based on access patterns.
- Use namespaced, predictable keys.
- Define an ownership convention for each key namespace.
- Define TTLs for temporary data.
- Avoid unbounded collections.
- Use `SCAN` instead of `KEYS` for production keyspace iteration.
- Understand the time complexity of commands.
- Keep multi-key access patterns compatible with Cluster if using it.

## **Application development**

- Reuse connection pools.
- Set connection and operation timeouts.
- Handle Redis errors explicitly.
- Make retryable operations idempotent.
- Use pipelines to reduce network round trips.
- Use transactions or scripts where atomic multi-step behavior is required.
- Keep Lua scripts short and predictable.
- Avoid synchronous Redis calls inside asynchronous request handlers.
- Do not assume Redis and PostgreSQL writes are atomic together.

## **Performance and memory**

- Set and monitor `maxmemory`.
- Choose an eviction policy intentionally.
- Monitor memory fragmentation.
- Avoid large blocking operations.
- Limit data structure growth.
- Monitor command latency.
- Measure actual application-level cache hit rates.
- Test under realistic concurrency and data volumes.

## **Reliability**

- Choose persistence settings based on the required RPO.
- Back up persistence files.
- Test restoration.
- Monitor replication health.
- Understand asynchronous replication behavior.
- Define failover procedures.
- Define stream retention and pending-message recovery.
- Test Redis outages and database-fallback behavior.

## **Security**

- Restrict network exposure.
- Enable suitable authentication and ACLs.
- Use TLS where appropriate.
- Restrict administrative commands.
- Protect credentials.
- Separate production and non-production environments.
- Avoid unnecessary sensitive data storage.
- Apply security patches and review license requirements.

# **5.24. Command-line quick reference**

| Task                     | Command                     |
| ------------------------ | --------------------------- |
| Connect                  | `redis-cli`                 |
| Connect to remote server | `redis-cli -h HOST -p PORT` |
| Authenticate             | `AUTH username password`    |
| Check connection         | `PING`                      |
| Get value                | `GET key`                   |
| Set value                | `SET key value`             |
| Set expiry               | `EXPIRE key 60`             |
| Get TTL                  | `TTL key`                   |
| Delete key               | `DEL key`                   |
| Check key existence      | `EXISTS key`                |
| Inspect key type         | `TYPE key`                  |
| List keys incrementally  | `SCAN 0`                    |
| Inspect server           | `INFO`                      |
| Inspect memory           | `INFO memory`               |
| Check slow commands      | `SLOWLOG GET 20`            |
| Inspect clients          | `CLIENT LIST`               |
| Inspect replication      | `INFO replication`          |
| Create snapshot          | `BGSAVE`                    |
| Rewrite AOF              | `BGREWRITEAOF`              |
| Check ACL users          | `ACL LIST`                  |
| Inspect latency          | `LATENCY DOCTOR`            |
| Shut down                | `SHUTDOWN`                  |

**Remember:** `KEYS *` is appropriate for limited development inspection, not for routine production keyspace enumeration. `SCAN` provides incremental iteration, although callers must still tolerate duplicates and account for keys changing during iteration.

# **5.25. Practical exercises**

These exercises progress from basic usage to production architecture.

### **Exercise 1 — Basic key-value operations**

Create and retrieve:

```
user:1001:name
user:1001:email
user:1001:status
```

Set an expiry and inspect the TTL.

### **Exercise 2 — Merchant hash**

Create a merchant hash with:

```
merchant_id
name
status
currency
city
```

Update individual fields and increment a transaction counter.

### **Exercise 3 — Terminal presence**

Implement a heartbeat mechanism:

```
terminal:<id>:presence
```

Each heartbeat should refresh a TTL.

Test what happens when heartbeats stop.

### **Exercise 4 — Leaderboard**

Use a sorted set to maintain the ten most active merchants.

Implement score updates and ranking queries.

### **Exercise 5 — Rate limiter**

Implement a fixed-window rate limiter using Lua.

Test:

- Multiple concurrent requests.
- Expiry behavior.
- Requests exactly at a boundary.
- Redis failure behavior.
- Retry behavior.

### **Exercise 6 — Redis Streams**

Implement:

- Producer.
- Consumer group.
- Multiple consumers.
- Acknowledgement.
- Pending-message inspection.
- Consumer crash simulation.
- Recovery using `XAUTOCLAIM`.

### **Exercise 7 — Python integration**

Build a Python service that:

- Loads merchant data from PostgreSQL.
- Caches it in Redis.
- Applies TTL.
- Invalidates the cache after an update.
- Reports cache hits and misses.

### **Exercise 8 — Rust integration**

Build a Tokio-based worker that:

- Uses a Redis connection manager.
- Reads terminal status.
- Writes heartbeat state.
- Publishes events to a Redis Stream.
- Handles Redis timeouts and connection errors.

### **Exercise 9 — Reliability testing**

Test:

- Redis restart.
- Replica loss.
- Primary failover.
- AOF recovery.
- Memory limit reached.
- Cache miss surge.
- Stream consumer crash.

Document the effects on the application and the recovery behavior.

# **5.26. Knowledge assessment**

You should be able to explain the following without relying on notes.

**Foundations**

1. What is Redis, and why is it described as a data-structure server?
2. What is RESP?
3. How does Redis's command-execution model affect latency?
4. What is a keyspace?
5. How do Redis data types differ?

**Data structures**

6. When would you choose a hash over a JSON document?
7. What is the difference between a list and a stream?
8. What is the purpose of a sorted set?
9. What is HyperLogLog used for?
10. Why is Pub/Sub not equivalent to a durable message queue?

**Atomicity and coordination**

11. What is the difference between a pipeline and a transaction?
12. What does `WATCH` do?
13. Why do Redis transactions not offer conventional SQL rollback behavior?
14. Why should Lua scripts be short?
15. Why is a simple expiring lock not sufficient for every distributed coordination problem?

**Caching and memory**

16. Explain cache-aside.
17. What causes a cache stampede?
18. What is a negative cache?
19. What is the difference between LRU and LFU?
20. What happens when `maxmemory` is reached?

**Reliability**

21. What are the differences between RDB and AOF?
22. What does asynchronous replication mean?
23. Why does `WAIT` not make Redis strongly consistent?
24. What is Redis Sentinel?
25. What is the difference between Sentinel and Cluster?

**Production engineering**

26. How would you monitor memory and latency?
27. Why is `KEYS *` dangerous in production?
28. How should Redis credentials be protected?
29. When should Redis not be used as the source of truth?
30. How would you design Redis use in a payment-switch architecture?

# **5.27. Further reading and official references**

These are the most useful primary resources for further study:

1. [Redis data types](https://redis.io/docs/latest/data-types/?utm_source=chatgpt.com) — strings, hashes, lists, sets, sorted sets, streams, and specialized structures.
2. [Redis commands](https://redis.io/docs/latest/commands/?utm_source=chatgpt.com) — full command reference and complexity.
3. [Redis transactions](https://redis.io/docs/latest/develop/using-commands/transactions/?utm_source=chatgpt.com) — `MULTI`, `EXEC`, `WATCH`, and transaction semantics.
4. [Redis Lua scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/?utm_source=chatgpt.com) — server-side scripting and atomic execution.
5. [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/?utm_source=chatgpt.com) — producers, consumers, groups, pending entries, and retention.
6. [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/?utm_source=chatgpt.com) — RDB, AOF, and recovery.
7. [Redis replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/?utm_source=chatgpt.com) — primary-replica replication and synchronization.
8. [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/?utm_source=chatgpt.com) — high availability and failover.
9. [Redis Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/?utm_source=chatgpt.com) — hash slots, redirections, and resharding.
10. [Redis security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/?utm_source=chatgpt.com) — ACLs, authentication, and TLS.
11. [Redis eviction](https://redis.io/docs/latest/develop/reference/eviction/?utm_source=chatgpt.com) — memory limits and eviction behavior.
12. [Redis Python client](https://redis.io/docs/latest/develop/clients/redis-py/?utm_source=chatgpt.com) — Python client integration.
13. [Rust Redis crate](https://docs.rs/redis/latest/redis/?utm_source=chatgpt.com) — Rust client API and asynchronous integration.
14. [Redis licensing](https://redis.io/legal/licenses/?utm_source=chatgpt.com) — licensing by version and distribution.