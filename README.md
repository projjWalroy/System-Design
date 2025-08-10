# 🧠 System Design Notes

This document captures core learnings from Day 1 and Day 2 of system design study. It covers foundational architecture principles, scaling strategies, caching, messaging systems, and storage considerations.

---

## 📅 Day 1: Core Concepts

### 🚀 Spiral vs Incremental Development

- **Spiral-Based**: Iterative improvements in cycles.
- **Incremental-Based**: Starts with minimal setup (Day 0) and gradually adds features.
- **Goal**: Build intuition → Think about scalability early.

---

### 🕒 Epoch Seconds

- Convert datetime to an integer format.
- **Epoch**: Seconds since `1st Jan 1970`.

---

## 🗄️ TTL and Auto Delete

### TTL (Time-To-Live)

- Defines how long cached data is valid.
- Avoids need for cron jobs — the database auto-expires stale data.

### ⚙️ Implementations

| Feature       | Redis           | DynamoDB        |
|--------------|------------------|------------------|
| Persistence   | ❌ In-memory     | ✅ Yes           |
| Vendor Lock   | ✅ Possible      | ❌ AWS Managed   |
| Extensibility | ⚠️ Limited       | ✅ Scalable      |
| TTL Support   | ✅ Yes           | ✅ Yes           |

---

## 🔌 Connection Pooling

### Problem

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

## ⚖️ Scaling Strategies

### Horizontal Scaling vs Vertical Scaling

| Aspect                 | Horizontal Scaling                                   | Vertical Scaling                                 |
|------------------------|------------------------------------------------------|--------------------------------------------------|
| Resource Addition      | Add more servers                                     | Upgrade individual machine                       |
| Cost Effectiveness     | More cost-effective for large systems               | Initially cheap, expensive long-term             |
| Flexibility            | High                                                 | Limited                                          |
| Fault Tolerance        | High (no single point of failure)                    | Low                                              |
| Performance            | Increases with distributed load                      | Limited by hardware                              |
| Complexity             | High (coordination required)                         | Low (easier to manage)                           |
| Applicability          | Massively scalable systems                           | Moderate load systems                            |
| Load Balancing         | Required                                             | Optional                                         |
| Machine Communication  | Over network                                         | Interprocess (on single machine)                 |

**📝 Note:** In horizontal scaling, dependent components must also scale → **bottom-up approach** is needed.

---

## 🧼 Importance of Soft Delete

- DBs use **B+ trees**.
- Deletion causes tree rebalancing → costly.
- **Soft delete** avoids this by just marking as deleted.

---

## 📦 Data Storage Format

- **Body (Long Text)**: Stored as a **reference** (pointer).
- **Bio (VARCHAR)**: Stored **inline** with other columns.

---

## 📆 DateTime Handling

- Stored differently across DBs.
- Always normalize to avoid inconsistencies.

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

4. **CDN**
    - Cache at edge locations (e.g., Cloudflare).

5. **Disk-Level Caching**
    - OS or App-controlled file-based cache.

6. **Load Balancer Caching**
    - Response caching, sticky sessions.

---

## 💽 Why Storage Like Disk Has Limits?

- Hardware constraints (spinning disks, SSD write cycles, etc.).

---

## 📖 Read Replicas

- Read-only copy of the primary DB.
- Used to offload read traffic and improve scalability.
- No write support.

---

## 🧩 Sharding

- Splits DB into **logical partitions (shards)**.
- Each shard has the same schema.
- Each row exists in **only one shard**.
- Data distributed across machines.

### Benefits

- Improves scalability.
- Reduces single DB bottleneck.

---

## 🔁 Delegation Principle

> What does not need to be done in real time, **should not** be done in real time.

---

## 📬 Messaging Patterns

### 📨 Message Queue (SQS, RabbitMQ)

- Homogeneous consumers.
- Consumers pull, process, and delete messages.
- **Visibility timeout** ensures reliability.

### 📡 Message Stream (Kafka, Kinesis)

- Heterogeneous consumers.
- Messages persist and are read via offset.
- Each **topic** has `n` **partitions**.
- Messages are **ordered within partitions** (not across topics).
- **#Consumers = #Partitions**

### Kafka Internals

- Producer sends message to topic.
- Partitioning based on hash key.
- Best suited for real-time analytics and processing.

---

## 🔄 Polling Strategies

### Short Polling

- Client sends requests every few seconds.
- High HTTP overhead.
- Can return empty responses.

### Long Polling

- Server holds request open until data is available.
- Connection is re-established on timeout.
- Less overhead than short polling.

| Feature               | Short Polling                            | Long Polling                            |
|------------------------|-------------------------------------------|------------------------------------------|
| Trigger                | Timer-based                              | Data availability-based                 |
| Response               | Can be empty                             | Only sent when data available           |
| Network Traffic        | High                                     | Moderate                                |
| Preference             | Less preferred                           | More preferred                          |

---

## 🔌 WebSockets

- **Persistent**, bidirectional connection.
- Server can **push data** to client.
- Low-latency, real-time communication.

### Use Cases

- Real-time chat
- Stock market tickers
- Multiplayer games

---

## 📢 Server Sent Events (SSE)

- **Unidirectional**: Server → Client.
- Lightweight compared to WebSockets.
- Used for logs, dashboards, stock tickers.

---

## ✅ Checklist

- [ ] Hands-on with Redis TTL cache
- [ ] Compare Redis vs Memcached
- [ ] Kafka stream consumer group demo
- [ ] Soft delete implementation in DB
- [ ] CDN performance testing (Cloudflare/AWS CloudFront)
- [ ] WebSocket vs SSE benchmark

---

## 📌 Key Takeaways

- Choose **horizontal scaling** for long-term growth.
- Use **connection pooling** to avoid TCP overhead.
- Use **soft delete** to reduce DB rebalance costs.
- Cache across multiple levels for optimal performance.
- Message queues are for homogeneous consumers; streams for heterogeneous.
- Prefer **long polling or WebSockets** for real-time needs.

