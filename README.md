# 🧠 System Design Notes

This document captures core learnings from Day 1 and Day 2 of system design study. It covers foundational architecture principles, scaling strategies, caching, messaging systems, and storage considerations.

---

## 📅 Day 1: Core Concepts

### 🚀 Spiral vs Incremental Development

- **Spiral-Based Approach**: Iterative development with continuous improvement.
- **Incremental-Based Approach**: Begins with a minimal system (Day 0) and evolves over time.

---

### 🕒 Epoch Time

- Convert datetime to an integer format.
- **Epoch**: Seconds since `1st Jan 1970`.

---

## 🗄️ TTL and Auto-Delete

### TTL (Time-To-Live)

- Defines how long cached data is valid.
- **Use Cases**:
  - Avoids cron jobs for cleanup.
  - Automatically expires stale entries.

### ⚙️ Implementations

| Feature       | Redis           | DynamoDB        |
|--------------|------------------|------------------|
| Persistence   | ❌ In-memory     | ✅ Yes           |
| Vendor Lock   | ✅ Possible      | ❌ AWS Managed   |
| Extensibility | ⚠️ Limited       | ✅ Scalable      |
| TTL Support   | ✅ Yes           | ✅ Yes           |

---

## 🔌 Connection Pooling

### ❗ Problem

- Every DB operation creates a new TCP connection.
- TCP requires:
  - 3-way handshake to **establish**.
  - 2-way teardown to **terminate**.

### ✅ Solution: Connection Pooling

- Pre-established DB connections.
- Lives on the API server.
- Reduces latency and overhead.

---

## 🧠 System Resource Management

| Resource | Scaling |
|----------|---------|
| Memory   | RAM     |
| CPU      | Compute |
| Disk     | Storage |
| Network  | Bandwidth |

---

## 📈 Scaling Strategies

### Horizontal Scaling

| Aspect                | Description |
|-----------------------|-------------|
| Adds Machines         | ✅ Yes      |
| Cost-effective        | ✅ Yes      |
| Flexibility           | ✅ High     |
| Fault Tolerance       | ✅ High     |
| Load Balancing        | ✅ Required |
| Complexity            | ❗ High     |
| Use Case              | High Scalability Needs |

### Vertical Scaling

| Aspect                | Description |
|-----------------------|-------------|
| Add Resources         | ✅ Yes      |
| Single Point of Fail. | ❗ Yes      |
| Easier to Implement   | ✅ Yes      |
| Hardware Limit        | ❗ Yes      |
| Use Case              | Moderate Scalability |

---

## 📦 Storage: Soft Deletes

- B+ Tree data structure.
- Deleting causes **rebalance**.
- **Soft delete** avoids overhead and allows recovery.

---

## 🧬 Data Types

- **Body (Long Text)**: Stored as a **reference** (pointer).
- **Bio (VARCHAR)**: Stored **inline** with other columns.

---

### 📅 DateTime Storage

- Varies across databases — watch for formatting inconsistencies.

---

## ⚡ Caching = "Glorified Hash Table"

---

# 📚 Day 2: Multi-Layered Caching

### 🧠 Caching Layers:

1. **API Server Memory (RAM)**
   - Fast, but not consistent across multiple servers.

2. **Database Views**
   - Pre-joined or pre-computed data.

3. **Browser Cache**
   - LocalStorage, SessionStorage.

4. **CDN Cache**
   - Caches static responses (images, CSS, JS).

5. **Disk-Level Caching**
   - File-based, OS-managed.

6. **Load Balancer Cache**
   - Response caching or sticky sessions.

---

## 💽 Disk Storage Limitations

- Constrained by hardware capabilities.

---

## 🔁 Read Replicas

- **Definition**: Read-only copies of primary DB.
- **Purpose**: Offload read operations and increase scalability.

---

## 🧩 Sharding

- **What**: Split database into smaller logical partitions (shards).
- **Why**: Performance, manageability, and horizontal scalability.

### 🔑 Key Points:

- Each shard has **same schema**.
- Each row appears in **only one shard**.
- Data distributed across **multiple machines**.

---

## 🧾 Delegation Principle

> “What doesn’t need to be done in real time, **should not be**.”

---

# 🔔 Messaging Systems

### 📨 Message Queue (SQS, RabbitMQ)

- **Homogeneous consumers** pull messages.
- Workflow:
  1. Message is added to the queue.
  2. Consumer pulls → processes → deletes.

---

### 📡 Message Stream (Kafka, Kinesis)

- **Heterogeneous consumers** iterate over the same stream.
- Messages are retained.
- Each **topic** has `n` **partitions**.
- Ordered within a partition.
- Consumer does:
  - Processing
  - Indexing (e.g., to Elasticsearch)

---

## 🧰 Summary

| Concept               | Key Insight |
|------------------------|-------------|
| Connection Pooling     | Save on TCP overhead |
| Caching                | Use multiple layers |
| Sharding               | Horizontal scaling technique |
| Message Queue          | Simple task delegation |
| Message Stream         | Supports multiple consumers |
| Scaling Strategy       | Choose based on fault tolerance and flexibility |
| Soft Delete            | Prevent costly rebalancing |
| Read Replicas          | Scale reads, offload primary |

---

## ✅ To-Do / Checklists

- [ ] Explore more on Redis vs Memcached TTL use-cases.
- [ ] Hands-on with Kafka partitioning and consumer groups.
- [ ] Setup a basic Redis TTL cache demo.
- [ ] Implement soft delete in a sample DB schema.
- [ ] Evaluate CDN performance caching using Cloudflare/AWS CloudFront.

---

## 📌 Notes

- Always assess whether a feature **needs real-time execution**.
- Prefer **horizontal scaling** for long-term system growth.
- Understand your **bottlenecks**: memory, CPU, disk, or network.
