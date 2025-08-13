# 🏗️ System Design Notes

---

## 📅 Day 1 - Fundamentals and Infrastructure

### ✅ Spiral-Based vs Incremental-Based Design

- **Start with Day Zero**: Understand the **requirements**, build intuition, and focus on **scalability**.
- Think **bottom-up**, especially when horizontally scaling.

---

### 🕒 Epoch Time

- Epoch time is the number of **seconds since Jan 1, 1970**.
- Used to store timestamps efficiently as integers.

---

### 🔁 TTL (Time-To-Live)

- TTL automatically deletes data after a certain time (e.g., 30s).
- Prefer **TTL** over **cron jobs** when using:
    - **Redis**
    - **DynamoDB**

> In caching, TTL defines how long the data should be kept before it's invalidated.

---

### 🗃️ DynamoDB vs Redis

| Feature         | DynamoDB                        | Redis                             |
|------------------|----------------------------------|------------------------------------|
| Persistence      | ✅ Yes                           | ⚠️ Optional (mostly in-memory)     |
| Management       | ✅ Fully managed                  | ⚠️ Managed via third-party/cloud   |
| Vendor Lock-in   | 🔁 Moderate                      | ⚠️ High                            |
| Time Sensitivity | ⚠️ Less ideal                    | ✅ Excellent (TTL support)         |
| Extensibility    | ✅ Good                           | ⚠️ Limited in complex use cases    |

---

### 🔗 Connection Pooling

- Opening a **new DB connection** per query is costly due to:
    - 3-way TCP handshake
    - 2-way TCP teardown
- **Connection Pooling** avoids this by:
    - Reusing persistent TCP connections
    - Running as a **library on API server**

> ⚙️ Saves CPU, memory, and network overhead.

---

### 🔢 Resource Scaling

| Resource Type | Description             |
|---------------|-------------------------|
| CPU           | Processing power        |
| Memory        | RAM (used for cache)    |
| Disk          | Persistent storage      |
| Network       | Bandwidth and latency   |

#### 🔼 Vertical Scaling

- Upgrade the existing machine (more RAM, CPU)
- Simpler but has hardware limits

#### 🔁 Horizontal Scaling

- Add more machines
- Better **fault tolerance**, **scalability**

> Prefer **horizontal scaling** in distributed systems, but watch for **dependent components** (use bottom-up design).

---

### ❌ Importance of Soft Delete

- Avoid hard delete due to **B+ Tree rebalancing** in DBs
- Use flags like `is_deleted`, `deleted_at`

---

### 🧠 Memory Types

- **VARCHAR** → stored inline
- **TEXT/BLOB** → stored as reference (in heap)

---

## 📦 Day 2 - Caching, Scaling, and Messaging

---

### 🧰 Multi-Level Caching

1. **API Server Memory** – Fastest but inconsistent in multi-instance setups.
2. **Database Views** – Pre-computed joins, fast access.
3. **Browser Cache** – LocalStorage, IndexedDB.
4. **CDN Cache** – Static content (e.g., images, CSS).
5. **Disk-Level Caching** – At file system/block level.
6. **Load Balancer Caching** – Cached responses.

---

### 📏 Horizontal vs Vertical Scaling

| Aspect               | Horizontal Scaling                          | Vertical Scaling                          |
|----------------------|---------------------------------------------|--------------------------------------------|
| Resource Addition     | Add more machines                           | Upgrade a single machine                   |
| Cost Effectiveness    | Scales well over time                       | Becomes costly at large scale              |
| Flexibility           | Highly flexible                             | Limited                                    |
| Fault Tolerance       | Better                                      | Single point of failure                    |
| Performance           | Distributed load                            | Limited by hardware                        |
| Complexity            | Higher (needs orchestration)                | Simpler                                    |
| Applicability         | For large scale, distributed systems        | Moderate systems                           |
| Load Balancing        | Essential                                   | Less critical                              |
| Communication         | Requires inter-machine communication        | Internal process communication             |

---

### 🔁 Read Replicas

- Offloads **read traffic** from primary DB.
- Ensures high **availability** and **performance** in read-heavy systems.

---

### 📂 Sharding

- Horizontal DB partitioning.
- Each shard:
    - Same schema
    - Distinct data rows
- Reduces load per DB instance

---

### 🎯 Delegation

- Delay tasks that **don’t need real-time execution**.
- Offload to async systems (e.g., background workers).

---

### 📬 Messaging: Queue vs Stream

| Feature              | Message Queue (SQS, RabbitMQ)                   | Message Stream (Kafka, Kinesis)                  |
|----------------------|--------------------------------------------------|--------------------------------------------------|
| Consumers            | Homogeneous                                     | Heterogeneous                                    |
| Message Delivery     | Pulled, processed, and deleted                  | Persistent logs read by multiple consumers       |
| Partitioning         | NA                                              | ✅ Partitions (guaranteed order within)          |
| Use Case             | Task queue, real-time processing                | Event sourcing, indexing, analytics              |

> One consumer per partition: `#Consumers = #Partitions`

---

### 🧵 Concurrency & Communication

#### RPC

- Remote Procedure Call
- Server does heavy lifting

#### Polling

| Type           | Description                                         |
|----------------|-----------------------------------------------------|
| Short Polling  | Periodic requests regardless of data availability  |
| Long Polling   | Wait until data is available before responding     |

#### WebSockets

- Persistent, **bi-directional** connection.
- Used for real-time apps (chat, stock updates).

#### Server-Sent Events (SSE)

- **Unidirectional**, server → client only.
- Lightweight alternative to WebSocket.

---

## 🗄️ Day 3 - Relational Databases & Locking

---

### 🧪 ACID Properties

- **A**tomicity
- **C**onsistency
- **I**solation
- **D**urability

---

### 🔐 Locking (Pessimistic)

| Type            | Description                                           |
|-----------------|-------------------------------------------------------|
| Shared Lock     | `FOR SHARE` → other transactions can **read only**   |
| Exclusive Lock  | `FOR UPDATE` → blocks read/write by others           |
| Skip Locked     | `FOR UPDATE SKIP LOCKED` → skip locked rows          |
| Nowait          | `FOR UPDATE NOWAIT` → fails if row is locked         |

> Prevents race conditions and ensures data consistency.

---

### ⚙️ How Locking Works

- Uses **mutex** (CPU-level) to serialize access
- Ensures consistency under concurrent access

---

### 🔑 Distributed KV Store over Relational DB

#### Requirements:

- `get`, `put`, `delete`, `TTL`
- Infinite scalability

#### Schema Tricks:

- Use `expired_at`, `is_deleted`
- Use `UPSERT/REPLACE INTO` to avoid separate checks

#### TTL Implementations:

1. **Batch deletion** (via cron)
2. **Lazy deletion** (delete on access)
3. **Random sampling** (with a % threshold)

---

## 📚 Day 4 - NoSQL Databases

---

### 📊 NoSQL Overview

- Non-relational
- Schema-less or flexible schema
- Scales horizontally

---

### 📄 Document DB (e.g. MongoDB)

- JSON-based
- Complex querying supported
- Good for nested, hierarchical data

---

### 🔑 Key-Value Store (e.g. Redis, DynamoDB)

- Highly partitioned
- Simple get/put/delete
- No querying, just key-based access

---

### 📁 Column-Oriented DB (e.g. Redshift, Cassandra)

- Data stored **by column** instead of row
- Efficient for analytics workloads
- Read only selected columns

📖 [Read Foundational Paper on C-Store (Column DB)](https://web.stanford.edu/class/cs345d-01/rl/cstore.pdf)

---

### 🔗 Graph DB (e.g. Neo4j, AWS Neptune)

- Data modeled as **nodes and edges**
- Used for:
    - Social networks
    - Fraud detection
    - Recommendation engines

---

### 🧩 When to Use SQL vs NoSQL

| Use Case                | SQL                          | NoSQL                             |
|-------------------------|------------------------------|-----------------------------------|
| Schema                  | Fixed schema                 | Flexible schema                   |
| Relationships           | Strong foreign key support   | No support for joins              |
| ACID Transactions       | ✅ Yes                       | ⚠️ Often eventual consistency     |
| Scalability             | Moderate                     | High (via sharding)              |
| Use Case                | Banking, ERP, Inventory      | Logs, analytics, real-time feeds |

---

### 🔁 Redis PubSub & WebSockets

- Redis supports **Pub/Sub** for real-time messaging
- Every client maintains **1 WebSocket connection**
- Browsers: max **6 concurrent TCP** → multiplex communication

> Use **Edge servers** to handle persistent WebSocket connections efficiently.

---

## 🔚 The End — More to Come?

This is a strong foundational readme. You can keep expanding it as you dive deeper into:

- CAP theorem
- Microservices architecture
- Distributed consensus (Raft, Paxos)
- CDN & Edge computing
- Rate limiting & Throttling
- Load testing strategies

---
