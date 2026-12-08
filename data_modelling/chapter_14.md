# Chapter 14: Key-Value Modeling (DynamoDB & Redis): Single-Table Design and Access-Pattern-First Schemas

### Learning Objectives
By the end of this chapter, you will be able to:
- Master the **Access-Pattern-First** design methodology: why modeling without a complete query catalog is catastrophic in key-value systems.
- Deconstruct Amazon DynamoDB internals: Partition Keys (PK), Sort Keys (SK), and Item Collections.
- Implement **Single-Table Design**: overload generic partition and sort keys to store heterogeneous entity graphs in a single physical table.
- Leverage Global Secondary Indexes (GSI), Local Secondary Indexes (LSI), and Sparse Indexes without exhausting throughput capacity.
- Mitigate **Hot Partitions** using write salting and design in-memory caching topologies using Redis data structures.

---

### The Architect's Perspective: The Inversion of Data Modeling
In relational database modeling, you model the *data first* (entities, relationships, 3NF normalization) and worry about access queries later. Relational query planners allow you to slice, filter, and join data arbitrarily using SQL.

In Key-Value and Wide-Column systems like Amazon DynamoDB, **this workflow is completely inverted**:
1. You **cannot** design a schema until you have documented 100% of the application's read and write access patterns.
2. There is no query planner, no ad-hoc joins, and no full-table scans permitted in production OLTP.
3. If an un-modeled query pattern emerges six months after deployment, you cannot simply write a `SELECT` statement with a new `WHERE` clause. You must synthesize a new index, migrate data, or redesign the key schema.

DynamoDB trades ad-hoc flexibility for **deterministic single-digit millisecond latency at any scale**—whether your table contains 10 megabytes or 10 petabytes.

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="3" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">RELATIONAL VS SINGLE-TABLE DYNAMODB</th>
    </tr>
    <tr>
      <th style="border: 1px solid #000000; padding: 8px 12px; background-color: #f9f9f9; text-align: left; font-weight: bold; width: 18%;">Architectural Axis</th>
      <th style="border: 1px solid #000000; padding: 8px 12px; background-color: #f9f9f9; text-align: left; font-weight: bold; width: 27%;">Relational (PostgreSQL / MySQL)</th>
      <th style="border: 1px solid #000000; padding: 8px 12px; background-color: #f9f9f9; text-align: left; font-weight: bold; width: 55%;">Single-Table DynamoDB</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Schema Philosophy</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Normalize entities across tables</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Consolidate all entities into ONE table</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Join Mechanism</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">CPU-intensive relational joins</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Pre-computed adjacency in Item Collection</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Latency Profile</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Fluctuates with table volume/joins</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Deterministic (3-8ms) regardless of scale</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Query Flexibility</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Infinite ad-hoc SQL flexibility</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Fixed strictly to pre-planned patterns</td>
    </tr>
  </tbody>
</table>

> **Pause and Think #1:** Why does Amazon CTO Werner Vogels advocate for putting Customers, Orders, Products, and Invoices into a *single* DynamoDB table instead of creating four separate tables?

---

## 14.1 DynamoDB Storage Internals: Partition Keys and Sort Keys

DynamoDB organizes physical storage into 10 GB partitions distributed across SSD clusters:

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
flowchart TD
    KEY["Composite Primary Key: (Partition Key + Sort Key)"] --> HASH["Hash Function: MD5(Partition Key)"]
    HASH --> PART["Routes to Physical Storage Partition (Node)"]
    PART --> BTREE["Sort Key B-Tree Index: Fast Range Queries & Sorting"]
    BTREE --> ITEMS["Contiguous Item Collection in Memory/Disk"]
```
*Figure 14.1: DynamoDB Physical Partition Routing.*
*How to read this: The Partition Key routes traffic to a physical partition via hashing; within that partition, items are stored physically sorted by the Sort Key in a B-Tree.*

---

### The Two Primary Key Structures
1. **Simple Primary Key (Partition Key Only):**
   - Direct key-value lookup: `GetItem(PK = 'USER#123')`.
   - Strictly $O(1)$ point lookups. No range scans, no sorting.
2. **Composite Primary Key (Partition Key + Sort Key):**
   - The **Partition Key (PK)** determines the physical node location.
   - The **Sort Key (SK)** determines the physical sorted order of items inside that partition.
   - Enables rich range queries: `begins_with()`, `between`, `<`, `>`, and `ORDER BY` directly within the partition.

### The Item Collection Concept
All records that share the **exact same Partition Key** belong to the same **Item Collection**. 
Because items in an item collection reside contiguously on the same physical SSD storage partition, a single `Query` API call can fetch a customer profile and all their recent orders in **one single disk seek with zero joins**.

---

## 14.2 Single-Table Design: Overloading Keys

Instead of creating separate tables for `Users`, `Orders`, and `Products`, Single-Table Design merges them into one physical table using **generic key names**: `PK` (String) and `SK` (String).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
flowchart TD
    subgraph SINGLE_TABLE["Single Physical Table: EnterpriseApp"]
        U1["PK: USER#101 | SK: METADATA (User Profile Record)"]
        O1["PK: USER#101 | SK: ORDER#2026-10-01 (Order Record)"]
        O2["PK: USER#101 | SK: ORDER#2026-10-15 (Order Record)"]
        P1["PK: PROD#900 | SK: METADATA (Product Record)"]
    end
```
*Figure 14.2: Single-Table Key Overloading Architecture.*
*How to read this: Multiple entity types coexist in the same table; prefixing keys with entity names (`USER#`, `ORDER#`) allows querying related heterogeneous records in a single request.*

### How Single-Table Solves Multiple Access Patterns

| Access Pattern | API Call | Key Condition Expression | Returned Data |
| :--- | :--- | :--- | :--- |
| **Get User Profile** | `GetItem` | `PK = 'USER#101' AND SK = 'METADATA'` | The single user profile record. |
| **Get User + All Orders** | `Query` | `PK = 'USER#101' AND SK begins_with('')` | User profile AND all order rows in 1 round trip! |
| **Get User Orders in Range** | `Query` | `PK = 'USER#101' AND SK BETWEEN 'ORDER#2026-01' AND 'ORDER#2026-06'` | Only orders placed within the date window. |
| **Get Product Details** | `GetItem` | `PK = 'PROD#900' AND SK = 'METADATA'` | The product metadata record. |

---

## 14.3 Secondary Indexes: GSI, LSI, and Sparse Indexes

When an access pattern requires querying by an attribute other than the primary key, we construct secondary indexes:

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="3" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">GSI VS LSI COMPARISON MATRIX</th>
    </tr>
    <tr>
      <th style="border: 1px solid #000000; padding: 8px 12px; background-color: #f9f9f9; text-align: left; font-weight: bold; width: 18%;">Architectural Axis</th>
      <th style="border: 1px solid #000000; padding: 8px 12px; background-color: #f9f9f9; text-align: left; font-weight: bold; width: 27%;">Global Secondary Index (GSI)</th>
      <th style="border: 1px solid #000000; padding: 8px 12px; background-color: #f9f9f9; text-align: left; font-weight: bold; width: 55%;">Local Secondary Index (LSI)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Partition Key</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Can define an entirely NEW PK/SK</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Must share the base table's Partition Key</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Creation Timing</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Created anytime (online DDL)</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Defined ONLY at initial table creation</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Consistency</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Eventual consistency only</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Supports Strong Consistency</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Size Limits</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Unlimited (Scales infinitely)</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Restricts Item Collection to max 10 GB!</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Throughput (RCU)</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Provisioned independently</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Consumes base table provisioned capacity</td>
    </tr>
  </tbody>
</table>

### The Sparse Index Pattern
In DynamoDB, a secondary index only indexes an item if the item **actually contains the attributes defined in the index's key schema**.
- If an attribute does not exist on a row, it is simply **omitted from the index**.
- **Use Case:** You have 10 million orders, but only 5,000 are in `'PENDING_REVIEW'` status.
  - Create a GSI on `(status, created_at)`.
  - For normal completed orders, do *not* populate the `status` attribute.
  - The GSI contains only the 5,000 pending orders! Querying the GSI scans a tiny, high-speed index rather than 10 million rows.

---

## 14.4 Mitigating Hot Partitions: Key Salting

A single physical DynamoDB partition has strict hard limits: **1,000 Write Capacity Units (WCU)** and **3,000 Read Capacity Units (RCU)** per second.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
flowchart TD
    HOT["Hot Key: 'EVENT#ELECTION_2026' (15,000 writes/sec)"] --> SALT["Key Salting: Append Random Suffix (0 to 15)"]
    SALT --> P0["PK: EVENT#ELECTION_2026#0 (Node A)"]
    SALT --> P1["PK: EVENT#ELECTION_2026#1 (Node B)"]
    SALT --> P15["PK: EVENT#ELECTION_2026#15 (Node P)"]
```
*Figure 14.3: Write Sharding / Key Salting to Eliminate Hotspots.*
*How to read this: Appending random numeric salts distributes write traffic across 16 independent physical partitions, multiplying throughput by 16x.*

### The Salting Mechanism:
When writing high-velocity telemetry or voting records for a single entity:
$$\text{PartitionKey} = \text{"VOTE\#CANDIDATE\_A\#"} + \text{random}(0, N)$$
- Writes are evenly spread across $N$ physical storage partitions, scaling write throughput horizontally.
- To read the total count, the application performs $N$ parallel `Query` requests and sums the results (Scatter-Gather).

---

## 14.5 Redis: In-Memory Data Structures and Caching Patterns

While DynamoDB handles durable cloud-native document/key-value storage, **Redis** serves as the ultra-low latency ($< 1\text{ ms}$) in-memory data structure engine.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
flowchart TD
    APP["Application Tier"] --> CACHE{"Is key in Redis Cache?"}
    CACHE -->|Cache Hit (0.5 ms)| RET["Return In-Memory Data"]
    CACHE -->|Cache Miss| DB["Query Durable Database (15 ms)"]
    DB --> POP["Populate Redis Cache with TTL"]
    POP --> RET
```
*Figure 14.4: The Classic Cache-Aside (Lazy Loading) Architecture.*
*How to read this: Applications check Redis first; on a cache miss, data is fetched from the primary database, populated into Redis with a Time-To-Live (TTL), and returned.*

### Core Redis Data Structures Deconstructed

| Data Structure | Best Production Use Case | Primary Commands | Complexity |
| :--- | :--- | :--- | :--- |
| **String** | Token caching, simple objects, serialized JSON. | `GET`, `SET`, `INCR` | $O(1)$ |
| **Hash** | User sessions, object representation without JSON serialization overhead. | `HGET`, `HSET`, `HGETALL`| $O(1)$ |
| **Sorted Set (ZSET)**| Real-time gaming leaderboards, rate limiters, priority queues. | `ZADD`, `ZRANGEBYSCORE` | $O(\log N)$ |
| **Set** | Unique visitor tracking, friendship graphs, tag matching. | `SADD`, `SINTER`, `SMEMBERS`| $O(1)$ |
| **List** | Job queues, activity timelines, message buffers. | `LPUSH`, `RPOP`, `BRPOP` | $O(1)$ |

---

## 14.6 STAR Architectural Case Study: Global E-Commerce Single-Table Order System

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">STAR METHOD ARCHITECTURE MATRIX</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Situation</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">E-Commerce: 80,000 checkout queries/sec, multi-table RDS database crashing.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Task</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Unify Customer, Order, and Shipment records into DynamoDB at &lt;8ms p99 latency.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Action</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Single-Table Design + GSI Inversion + Sparse Index on Pending Shipments.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Result</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">4.2ms p99 read latency, 100% predictable auto-scaling, $340k/yr infra save.</td>
    </tr>
  </tbody>
</table>

### 1. Situation
An online retailer processes **80,000 checkout operations and order inquiries per second** during flash sales.
- The legacy relational MySQL cluster crashed under connection pool exhaustion due to 4-table joins connecting `CUSTOMERS`, `ORDERS`, `LINE_ITEMS`, and `SHIPMENTS`.
- Attempting to cache joins in Redis failed because order state modified frequently, causing catastrophic cache invalidation storms.

### 2. Task
Architect a zero-maintenance, horizontally scalable DynamoDB Single-Table architecture that:
- **Fetches Full Order Graphs Instantly:** Returns an Order, its Customer details, and all Line Items in a **single round-trip call under 8ms p99**.
- **Supports Fulfillment Queries:** Allows warehouse workers to fetch all orders in `'PENDING_FULFILLMENT'` status sorted by purchase timestamp.
- **Eliminates Over-Provisioning:** Scales capacity automatically with zero downtime.

### 3. Action

#### Structural Decisions
1. **Consolidated Table Design:** Created a single table named `CommerceEngine` with primary key `(PK, SK)`.
2. **Access Pattern 1 (Get Order + All Line Items):**
   - `PK = 'ORDER#<order_id>'`
   - `SK = 'METADATA'` (stores customer snapshot, shipping address, total price).
   - `SK = 'ITEM#<sku>'` (stores individual line item quantity, price, title).
   - *Execution:* A single `Query(PK = 'ORDER#1001')` returns the order header and all line items in **one physical I/O operation**!
3. **Access Pattern 2 (Fulfillment Queue via Sparse GSI):**
   - Configured `GSI_1` with `GSI_PK = fulfillment_status` and `GSI_SK = order_date`.
   - Populated `fulfillment_status = 'PENDING'` *only* while orders await warehouse boxing. Once shipped, the attribute is removed, automatically evicting the row from the GSI.

```json
// Listing 14.1: Sample Single-Table Items in DynamoDB

// Item 1: Order Header
{
  "PK": "ORDER#94812",
  "SK": "METADATA",
  "customer_id": "CUST#401",
  "total_amount": 249.99,
  "fulfillment_status": "PENDING", // Sparse GSI Key!
  "order_date": "2026-10-15T08:30:00Z"
}

// Item 2: Line Item 1
{
  "PK": "ORDER#94812",
  "SK": "ITEM#TECH-MOUSE-01",
  "title": "Ergonomic Wireless Mouse",
  "quantity": 1,
  "unit_price": 49.99
}

// Item 3: Line Item 2
{
  "PK": "ORDER#94812",
  "SK": "ITEM#TECH-KEYBOARD-02",
  "title": "Mechanical Gaming Keyboard",
  "quantity": 1,
  "unit_price": 200.00
}
```

### 4. Result (Spoken Interview Script)
> *"By redesigning our commerce engine around DynamoDB Single-Table architecture, we eliminated multi-table relational joins entirely. Storing the order metadata and line items within the same contiguous Item Collection allowed our checkout services to retrieve complete order graphs in a single 4.2ms p99 query. Leveraging a Sparse Global Secondary Index on pending fulfillment reduced our warehouse polling scan costs by 98%. The platform effortlessly absorbed 80,000 requests per second on Black Friday with zero throttling, while slashing database hosting costs by $340,000 annually."*

---

## 14.7 Classroom Exercise: Real-Time API Rate Limiter in Redis

### Scenario
You are designing a distributed API Gateway serving 50 million requests per hour.
- Every API customer has a tier (e.g., Tier A: max 100 requests per rolling 60-second window).
- If a customer exceeds 100 requests in any rolling 60-second window, the gateway must return `HTTP 429 Too Many Requests`.
- The rate limiter must execute in **under 1 millisecond** and operate accurately across 20 distributed API gateway servers without race conditions.

### Exercise Instructions
1. Explain why a simple Redis `INCR` counter with a 60-second TTL fails the "rolling window" requirement.
2. Select the optimal Redis data structure and write the Lua script or command flow to enforce a true **Sliding Window Log** rate limiter.

<details>
<summary>Click to view model solution</summary>

#### 1. Why `INCR` Fails Rolling Windows
A simple `INCR key` with `EXPIRE key 60` implements a **Fixed Window**, not a **Sliding Window**.
- If a user sends 100 requests at 00:59, the counter resets at 01:00. The user can then send another 100 requests at 01:01. 
- Over the 2-second interval between 00:59 and 01:01, the user executed 200 requests, doubling their allowed capacity and overwhelming downstream microservices!

#### 2. Sliding Window Log via Redis Sorted Set (ZSET)
We represent every API call as an entry in a **Redis Sorted Set (ZSET)** where:
- `Key`: `rate_limit:<customer_id>`
- `Score`: The Unix epoch timestamp in milliseconds.
- `Value`: Unique request ID / timestamp.

```lua
-- Listing 14.2: Atomic Sliding Window Rate Limiter in Redis Lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2]) -- 60000 ms
local limit = tonumber(ARGV[3])  -- 100 requests
local clearBefore = now - window

-- 1. Remove all requests older than the rolling window
redis.call('ZREMRANGEBYSCORE', key, 0, clearBefore)

-- 2. Count current requests within the rolling window
local currentRequests = redis.call('ZCARD', key)

if currentRequests < limit then
    -- 3. Log current request timestamp
    redis.call('ZADD', key, now, now .. '-' .. redis.sha1hex(now))
    redis.call('EXPIRE', key, math.ceil(window / 1000))
    return 1 -- Allowed
else
    return 0 -- Rejected (HTTP 429)
end
```
- **Performance:** Executes atomically in memory in $\approx 0.4\text{ ms}$, preventing all race conditions across distributed gateway nodes.

</details>

---

## 14.8 How an Interviewer Will Probe This Topic

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="3" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">INTERVIEW PROBING ESCALATION LADDER</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold; text-align: center;">Level 1</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Foundational</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">"What is Single-Table Design, and why do architects use it?"</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold; text-align: center;">Level 2</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Structural Trade-off</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">"Why choose a GSI over an LSI in DynamoDB?"</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold; text-align: center;">Level 3</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Distributed Scales</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">"How do you detect and fix a Hot Partition in a live cluster?"</td>
    </tr>
  </tbody>
</table>

### Level 1: Foundational Mechanics
> **Interviewer:** *"Why would an architect choose DynamoDB Single-Table Design over standard multi-table design?"*
- **Candidate Strategy:** Emphasize physical I/O efficiency. DynamoDB charges for read capacity based on 4 KB blocks. In a multi-table design, fetching a customer and their three orders requires four independent HTTP/TCP network calls to four separate tables. In Single-Table Design, related heterogeneous entities share an Item Collection (same Partition Key), allowing the application to fetch the entire relational hierarchy in a **single round-trip Query API call**, cutting latency and consumed Read Capacity Units (RCUs) in half.

### Level 2: Secondary Index Trade-offs
> **Interviewer:** *"Why are Local Secondary Indexes (LSIs) dangerous in high-volume enterprise tables?"*
- **Candidate Strategy:** Cite the **10 GB Item Collection Limit**. When an LSI is defined on a DynamoDB table, any item collection (all records sharing the same Partition Key) is restricted to a maximum size of **10 gigabytes**. If that item collection exceeds 10 GB, DynamoDB rejects all further inserts with an `ItemCollectionSizeLimitExceededException`. Global Secondary Indexes (GSIs) do not have this restriction and can scale indefinitely. Unless you strictly require strong read consistency on an index, always prefer GSIs.

### Level 3: Extreme Scale & Partition Hotspots
> **Interviewer:** *"Your DynamoDB table is provisioned for 50,000 WCU, but writes are getting throttled at only 1,200 requests per second. How do you diagnose and resolve this?"*
- **Candidate Strategy:** Identify the **Hot Partition Bottleneck**:
  - Explain that DynamoDB partitions its total provisioned capacity across physical partitions, each capped at **1,000 WCU**.
  - A total provisioning of 50,000 WCU means DynamoDB has allocated 50 distinct physical storage partitions ($50 \times 1,000 = 50,000$).
  - If 1,200 writes per second hit the *same Partition Key* (e.g., a viral promotion or a single enterprise tenant), that specific physical partition exceeds its 1,000 WCU limit and throttles, even though 98% of total table capacity is idle!
  - *Fix:* Apply **Write Sharding (Key Salting)** by appending a random suffix `PK = "KEY#" + random(0, 15)`, distributing the writes across 16 physical partitions.

---

## 14.9 Mock Interview Dialogue

**Setting:** Technical Screen for a Staff Cloud Data Architect.  
**Interviewer:** Principal Systems Architect.  
**Candidate:** Senior Candidate.

**Interviewer:** *"We are building an analytics dashboard where users can filter orders by arbitrary combinations of 12 different search attributes. The team wants to use DynamoDB. What is your advice?"*

**Candidate:** *"I would advise strongly against DynamoDB for arbitrary multi-attribute search. DynamoDB requires declaring your query paths and secondary indexes upfront. A single table supports a maximum of 20 Global Secondary Indexes. If users can filter by arbitrary combinations of 12 columns, you would need hundreds of index combinations, which is impossible in DynamoDB. Forcing DynamoDB to answer arbitrary queries requires using the `Scan` API with filter expressions, which reads the entire multi-terabyte dataset from disk and discards non-matching rows, costing massive money and delivering multi-second latency."*

**Interviewer:** *"What is the correct polyglot architecture then?"*

**Candidate:** *"We pair DynamoDB with an inverted search engine like **Amazon OpenSearch (Elasticsearch)**. DynamoDB remains our high-speed, transactional Single-Table system of record for checkout and order processing. We enable **DynamoDB Streams**, streaming all committed order events into OpenSearch via AWS Lambda. The multi-attribute search dashboard queries OpenSearch, which natively supports arbitrary filtering, tokenization, and full-text search, preserving DynamoDB's single-digit millisecond performance for core OLTP."*

---

## 14.10 Chapter 14 Self-Check Quiz

#### Question 1
Why must an architect document 100% of an application's access patterns BEFORE designing a DynamoDB schema?
- [ ] A) Amazon Web Services requires access pattern documentation to approve cloud accounts.
- [ ] B) Key-value databases lack query planners and cannot perform ad-hoc SQL joins; data structures must be pre-aligned physically with exact query predicates.
- [ ] C) DynamoDB deletes tables that do not have documented access patterns.
- [ ] D) Sort keys only work if declared in business documents.

#### Question 2
What is the physical significance of an "Item Collection" in DynamoDB?
- [ ] A) A collection of JSON files stored in S3.
- [ ] B) All items in a table that share the exact same Partition Key, stored contiguously in sorted order on a single physical storage node.
- [ ] C) A database backup snapshot.
- [ ] D) A group of 10 tables.

#### Question 3
What is the primary operational risk of creating a Local Secondary Index (LSI) on a DynamoDB table?
- [ ] A) It disables all primary keys.
- [ ] B) It imposes a strict 10 gigabyte physical size ceiling on any individual Item Collection; exceeding 10 GB causes all subsequent inserts to fail.
- [ ] C) LSIs can only store integer numbers.
- [ ] D) LSIs double the cost of AWS hosting automatically.

#### Question 4
How does the "Sparse Index" pattern optimize Global Secondary Indexes (GSIs) in DynamoDB?
- [ ] A) It encrypts index keys.
- [ ] B) It only indexes items that actually contain the GSI's key attributes, allowing architects to filter out 99% of irrelevant records and maintain tiny, ultra-fast index structures.
- [ ] C) It deletes old records after 24 hours.
- [ ] D) It converts DynamoDB into an in-memory cache.

#### Question 5
What is the maximum write throughput capacity supported by a single physical DynamoDB partition before throttling occurs?
- [ ] A) 100 WCU
- [ ] B) 1,000 WCU
- [ ] C) 10,000 WCU
- [ ] D) Unlimited WCU

---

### Quiz Answers & Detailed Explanations

<details>
<summary>Click to view quiz answers</summary>

- **Question 1: B.** Unlike relational engines that dynamically assemble data via SQL joins, DynamoDB requires storing data in the exact physical structure demanded by queries. Designing the schema without knowing the query paths leads to unserviceable queries or expensive table scans.
- **Question 2: B.** An Item Collection comprises all rows sharing a partition key. Because they are co-located on the same SSD partition and pre-sorted by the sort key, queries over an item collection execute in a single disk seek.
- **Question 3: B.** When an LSI is configured, the total size of all items sharing a single partition key cannot exceed 10 GB. Exceeding this boundary causes DynamoDB to reject all further write operations for that partition key.
- **Question 4: B.** DynamoDB does not write an item to a GSI if the item lacks the GSI's partition key attribute. This enables building compact indexes containing only specific sub-states (e.g., pending tasks or open orders).
- **Question 5: B.** Every individual physical DynamoDB storage partition is hard-capped at 1,000 Write Capacity Units (WCU) and 3,000 Read Capacity Units (RCU) per second. Exceeding 1,000 writes/second on a single partition key triggers throttling, regardless of how much total capacity is provisioned at the table level.

</details>

---

## 14.11 Chapter Summary & Revision Toolkit

### Core Architectural Principles
1. **Access Patterns Dictate the Model:** Never design a Key-Value schema from entity models; design it directly from your application's query catalog.
2. **Co-Locate Heterogeneous Data:** Use Single-Table Design to fetch parent and child entities in a single round-trip `Query` over an Item Collection.
3. **Beware Hot Partitions:** A single partition key cannot exceed 1,000 WCU; use Write Sharding (Key Salting) to distribute viral traffic across parallel partitions.

### Anti-Patterns to Avoid
- **The Scan Reflex:** Running DynamoDB `Scan` operations in user-facing production APIs, causing table-wide disk reads and massive billing charges.
- **Relational Splitting:** Creating 10 separate DynamoDB tables and making 10 sequential HTTP requests from application code to stitch together related records.
- **Fixed Window Rate Limiting:** Using naive `INCR` commands in Redis instead of a Sliding Window Log (ZSET), permitting 2x traffic bursts across window boundaries.

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">QUICK REVISION CHEAT SHEET</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Access-First</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Design schema strictly around query catalog; NO ad-hoc joins allowed.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Item Collection</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">All items sharing the same PK; stored contiguously and sorted by SK.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Single-Table</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Overload PK/SK (e.g. USER#101, ORDER#501) to fetch related graphs in 1 query.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">GSI vs LSI</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Prefer GSI (unlimited size); avoid LSI (enforces 10 GB item collection limit).</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Sparse Index</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Populate GSI key only on target items (e.g. status='PENDING') to filter 99%.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Hot Partition</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Single PK capped at 1,000 WCU; solve with key salting: PK = ID + random(0, N).</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Redis Patterns</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Cache-Aside, Write-Through; use ZSET for rolling window rate limiters.</td>
    </tr>
  </tbody>
</table>
