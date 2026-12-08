# Chapter 2: Requirements Gathering for Data Architects: Access Patterns, Volumes, Latency, and SLAs

### Learning Objectives
By the end of this chapter, you will be able to:
- Transform vague business requirements into quantifiable technical data vectors: access patterns, cardinality, data volume, and read/write ratios.
- Calculate concrete storage footprints, IOPS demands, and memory working set sizes from first principles.
- Differentiate between p50, p95, and p99.9 latency SLAs and map them to physical storage and replication topologies.
- Evaluate consistency needs (ACID vs. Eventual Consistency) and disaster recovery thresholds (RPO and RTO).
- Frame requirements gathering during senior architecture interviews using a defensible, structured mathematical framework.

---

### The Architect's Perspective: The Illusion of "Feature-Driven" Modeling
Junior engineers design tables by reading product wireframes and creating a column for every input field. Senior architects know that UI wireframes describe *presentation*, not *information dynamics*.

Two systems with the exact same relational entities (e.g., `USERS`, `POSTS`, and `LIKES`) require radically different data models depending on access patterns and scale:
- **System A (Enterprise Internal Wiki):** 5,000 corporate users, 99.9% read-heavy, zero concurrency spikes, strong read-your-own-writes consistency. A normalized single-instance PostgreSQL database with a simple B-Tree index is ideal.
- **System B (Global Consumer Social Feed):** 50 million active users, 250,000 writes/second during viral events, asynchronous fan-out, eventual consistency acceptable within 5 seconds. A polyglot architecture with Cassandra/DynamoDB for feed timelines, Redis for counter caching, and Kafka for fan-out is required.

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">REQUIREMENTS VECTORS IN DATA MODELING</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Access Patterns</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Which queries run? What are the predicate filters, joins, and sort keys?</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Data Volumes</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Initial size, daily ingest rate, annual compounding, and retention policies.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Read/Write Ratio</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">100:1 (Read-heavy -&gt; cache/indexes) vs. 1:1 (Write-heavy -&gt; append-only/LSM)</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Latency SLAs</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Hard real-time (p99 &lt; 10ms) vs. Near real-time vs. Batch processing.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Consistency Needs</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Strict Serializable ACID vs. Causal Consistency vs. Eventual Reconciliation.</td>
    </tr>
  </tbody>
</table>

> **Pause and Think #1:** A business stakeholder tells you: *"We need our reporting dashboard to be real-time and fast."* What are the five clarifying questions you must ask before determining whether to query the OLTP database or build an asynchronous streaming pipeline?

---

## 2.1 The Core Vectors of Requirements Gathering

When gathering architectural requirements, senior architects probe five non-negotiable vectors:

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
flowchart TD
    REQ["Business Intent & User Stories"] --> V1["1. Access Pattern Profiling"]
    REQ --> V2["2. Volumetric & Sizing Projections"]
    REQ --> V3["3. Throughput & Read/Write Ratios"]
    REQ --> V4["4. Latency SLAs & Concurrency Ceilings"]
    REQ --> V5["5. Consistency & Disaster Recovery (RPO/RTO)"]
    V1 --> ARCH["Defensible Data Architecture & Model"]
    V2 --> ARCH
    V3 --> ARCH
    V4 --> ARCH
    V5 --> ARCH
```
*Figure 2.1: The Five Vectors of Requirements Gathering.*
*How to read this: Raw business intent must be decomposed across five quantitative dimensions before choosing an architecture or schema.*

---

### 1. Access Pattern Profiling
Access patterns dictate primary keys, clustering keys, and secondary indexes. You must identify:
- **Primary Read Predicates:** What attributes are in the `WHERE` clause? Are queries looking up exact keys (`account_id = ?`), ranges (`created_at BETWEEN ? AND ?`), or prefix wildcards?
- **Join Cardinality:** Which entities must be joined together in a single transaction, and what is the expected cardinality of the join (e.g., 1-to-5 vs. 1-to-500,000)?
- **Ordering and Pagination:** How is data sorted (`ORDER BY timestamp DESC`)? Is cursor-based pagination required to avoid deep-offset performance cliffs (`OFFSET 100000`)?

### 2. Volumetric & Capacity Sizing (The Math of Scale)
Never accept "we will have a lot of data." Calculate exact byte footprints:
$$\text{Row Size (Bytes)} = \sum \text{Average Attribute Byte Widths} + \text{Engine Row Header Overhead}$$
$$\text{Daily Ingestion} = \text{Rows/Day} \times \text{Row Size}$$
$$\text{Total Storage (3 Years)} = (\text{Daily Ingestion} \times 1095 \text{ days}) \times (1 + \text{Index Overhead Factor}) \times \text{Replication Factor}$$

#### Concrete Example:
- Payload: 500 bytes per record.
- Ingestion: 20 million events/day.
- Daily Raw Storage: $20,000,000 \times 500 \text{ bytes} \approx 10 \text{ GB/day}$.
- Annual Raw Storage: $10 \text{ GB} \times 365 \approx 3.65 \text{ TB/year}$.
- With 3 B-Tree indexes (+60% storage) and 3x cloud database replication:
  $$3.65 \text{ TB} \times 1.6 \times 3 \approx 17.52 \text{ TB/year}$$

### 3. Read/Write Ratio and Access Asymmetry
- **Extreme Read-Heavy (100:1 to 1000:1):** Optimize for retrieval. Denormalize, create covering indexes, deploy read-replicas, and introduce Redis/Memcached caching layers.
- **Balanced (10:1 to 1:1):** Standard OLTP. Maintain 3NF normalization to avoid update anomalies; index selectively.
- **Write-Heavy (1:10 to 1:100, e.g., IoT Telemetry, Financial Ledgers):** Optimize for ingestion. Avoid secondary B-Tree indexes (each index doubles write I/O). Favor append-only models, Log-Structured Merge (LSM) engines (Cassandra, RocksDB), or partitioned columnar storage.

### 4. Latency SLAs and Percentile Engineering
Senior architects never quote "average latency"—averages hide catastrophic outliers.
- **p50 (Median):** Represents typical user experience.
- **p95 / p99:** Dictates service-level agreements under peak load.
- **p99.9 (The Long Tail):** In distributed microservices where a single page load triggers 50 internal database calls, a p99.9 latency of 500ms guarantees that almost every customer experiences slow responses.

| Latency Tier | Threshold | Architectural Requirement |
| :--- | :--- | :--- |
| **Sub-millisecond** | $< 1 \text{ ms}$ | In-memory key-value cache (Redis), memory-mapped files, local cache |
| **Ultra Low** | $5 - 15 \text{ ms}$ | Clustered index lookup on SSD/NVMe, single-table NoSQL query |
| **Interactive OLTP** | $20 - 50 \text{ ms}$ | Normalized multi-table SQL join with warm buffer cache |
| **Near Real-Time** | $100 - 500 \text{ ms}$ | Complex aggregation, materialized view refresh, analytical search query |
| **Batch / Offline** | Seconds to Hours | Distributed data warehouse/lakehouse queries (Snowflake, Databricks) |

### 5. Consistency, RPO, and RTO
- **RPO (Recovery Point Objective):** The maximum tolerable period of data loss measured in time. An RPO of 0 means zero committed transactions can be lost, requiring synchronous multi-AZ or multi-region replication.
- **RTO (Recovery Time Objective):** The maximum allowable downtime before the system is restored. An RTO of 5 minutes demands automated database failover.

---

## 2.2 Sizing the Working Set: The 80/20 Rule in Memory Architecture

In high-performance database systems, disk I/O is the primary performance bottleneck. An NVMe SSD read takes $\approx 50 - 100 \text{ microseconds}$, whereas an in-memory L3/RAM cache read takes $\approx 50 - 100 \text{ nanoseconds}$ (a 1,000x difference).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
flowchart TD
    TOTAL["Total Stored Data: 10 TB"] --> COLD["Cold Historical Data (80%): 8 TB (Disk Storage)"]
    TOTAL --> HOT["Active Working Set (20%): 2 TB"]
    HOT --> RAM["Provisioned Database Buffer Pool RAM: 2.5 TB"]
```
*Figure 2.2: Memory Working Set Sizing for Low-Latency Databases.*
*How to read this: Total database size should not dictate RAM provisioning; calculate the active working set (typically recent 15-20% of data plus active indexes) to ensure high cache hit ratios.*

The **working set** consists of:
1. All active table rows accessed within a rolling time window (e.g., active user sessions or last 30 days of orders).
2. The complete index pages associated with those tables.

If your active working set is 400 GB, provisioning a database instance with 128 GB of RAM guarantees continuous cache eviction, disk thrashing, and elevated p99 latency spikes.

---

## 2.3 STAR Architectural Case Study: Flash Sale & Real-Time Inventory Reservation

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">STAR METHOD ARCHITECTURE MATRIX</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Situation</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">E-Commerce Flash Sale: 200,000 concurrent users fighting for 5,000 items.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Task</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Zero overselling, sub-15ms p99 reservation latency, audit reconciliation.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Action</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Decomposed model: Redis Lua atomic reservation + PostgreSQL async settlement.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Result</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">6.4ms p99 latency, 0 inventory oversells, 100% downstream order consistency.</td>
    </tr>
  </tbody>
</table>

### 1. Situation
An e-commerce retail platform launches high-profile flash sales. 
- During peak events, **200,000 concurrent shoppers** attempt to purchase a limited inventory of **5,000 flagship electronics items** within a 60-second window.
- The legacy relational model executed `SELECT stock FROM inventory WHERE item_id = ? FOR UPDATE` followed by `UPDATE inventory SET stock = stock - 1`.
- The database collapsed under row-lock contention on the single hot inventory row, causing transaction queue saturation, connection pool exhaustion, and widespread HTTP 504 gateway timeouts.

### 2. Task
Design an inventory reservation data architecture that meets strict requirements:
- **Integrity:** Absolutely zero overselling (hard inventory limit must never be breached).
- **Throughput & Latency:** Ingress reservation capacity of **25,000 requests/second** at **p99 latency $< 15\text{ ms}$**.
- **Resilience:** Unclaimed reservations must expire automatically after 10 minutes and return to the available stock pool without blocking transactional tables.

### 3. Action

#### Requirements Translation
- **Read/Write Profile:** Hyper-write contention on an extremely small key space (1 hot row).
- **Consistency Boundary:** Inventory decrement requires atomic isolation; financial payment settlement can be asynchronous.

#### Architectural Separation
We decoupled the **High-Velocity Reservation Context** from the **Durable Settlement Context**.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
flowchart TD
    CLI["Client Checkout Request"] --> REDIS["1. Redis: Atomic Lua Script Reservation"]
    REDIS -->|If Stock Available| KAFKA["2. Kafka: ReservationCreated Event"]
    REDIS -->|If Sold Out| ERR["Reject: HTTP 409 Out of Stock"]
    KAFKA --> WORKER["3. Consumer Worker"]
    WORKER --> PG["4. PostgreSQL: Durable Order & Payment Ledger"]
```
*Figure 2.3: Decoupled Real-Time Reservation and Durable Settlement Pipeline.*
*How to read this: High-concurrency lock contention is isolated in an in-memory single-threaded Lua script, protecting the relational database from row-level lock collapse.*

#### 1. In-Memory Reservation Model (Redis)
Utilized an atomic Redis Lua script executing single-threaded in memory, bypassing relational locking entirely:

```lua
-- Listing 2.1: Atomic Flash Sale Reservation in Redis Lua
local item_key = KEYS[1]
local user_id = ARGV[1]
local requested_qty = tonumber(ARGV[2])

local current_stock = tonumber(redis.call('GET', item_key) or '0')

if current_stock >= requested_qty then
    redis.call('DECRBY', item_key, requested_qty)
    local reservation_token = redis.sha1hex(user_id .. item_key .. redis.call('TIME')[1])
    redis.call('SETEX', 'reservation:' .. reservation_token, 600, user_id)
    return reservation_token
else
    return nil -- Insufficient stock
end
```

#### 2. Durable Relational Settlement Model (PostgreSQL)
Once the reservation token is generated, the order is placed on an asynchronous Kafka queue and committed durably to PostgreSQL:

```sql
-- Listing 2.2: Durable Relational Settlement Table
CREATE TABLE inventory_reservation (
    reservation_id UUID NOT NULL,
    item_id UUID NOT NULL,
    user_id UUID NOT NULL,
    reserved_quantity INT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'RESERVED',
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CLOCK_TIMESTAMP(),
    CONSTRAINT pk_inventory_reservation PRIMARY KEY (reservation_id),
    CONSTRAINT ck_positive_qty CHECK (reserved_quantity > 0),
    CONSTRAINT ck_reservation_status CHECK (status IN ('RESERVED', 'CONFIRMED', 'EXPIRED', 'CANCELLED'))
);

CREATE INDEX idx_reservation_expiry 
ON inventory_reservation (expires_at) 
WHERE status = 'RESERVED';
```

### 4. Result (Spoken Interview Script)
> *"By profiling the access patterns during requirements gathering, we recognized that 200,000 users hitting a single row in PostgreSQL represented an unsolvable row-lock serialization bottleneck. We decoupled the high-velocity reservation lock into an in-memory atomic Redis Lua script operating in sub-millisecond memory. This absorbed 25,000 reservations per second at a p99 latency of 6.4 milliseconds. Durable settlement occurred downstream via Kafka into PostgreSQL. We achieved zero overselling across 5,000 items, and relational CPU utilization remained under 22% throughout the entire sale event."*

---

## 2.4 Classroom Exercise: Ride-Sharing Driver Telemetry

### Scenario
You are the lead architect for an international ride-hailing company.
- **Scale:** 500,000 active drivers reporting their GPS coordinates every **4 seconds**.
- **Payload:** Each ping contains `driver_id` (UUID), `latitude` (FLOAT8), `longitude` (FLOAT8), `heading` (INT2), `speed` (INT2), and `recorded_at` (TIMESTAMP).
- **Access Patterns:**
  1. *Passenger App:* Finds the 10 closest available drivers within a 3-mile radius in under 20ms.
  2. *Driver Safety Compliance:* Queries historical speed and location profiles over a 90-day window for incident investigation.

### Exercise Instructions
1. Calculate the daily raw ingestion volume in bytes.
2. Determine why a single relational table cannot serve both access patterns efficiently.
3. Propose an optimal dual-path data architecture.

<details>
<summary>Click to view model solution</summary>

#### 1. Volumetric Calculation
- **Pings per second:** $500,000 \text{ drivers} / 4 \text{ seconds} = 125,000 \text{ writes/sec}$.
- **Daily event count:** $125,000 \times 86,400 \text{ seconds} = 10,800,000,000 \text{ (10.8 Billion pings/day)}$.
- **Record Size:**
  - `driver_id`: 16 bytes (UUID)
  - `latitude` + `longitude`: 16 bytes ($2 \times 8 \text{ bytes}$)
  - `heading` + `speed`: 4 bytes ($2 \times 2 \text{ bytes}$)
  - `recorded_at`: 8 bytes
  - Overhead & metadata: ~16 bytes
  - Total per record: $\approx 60 \text{ bytes}$.
- **Daily Raw Storage:** $10.8 \text{ Billion} \times 60 \text{ bytes} \approx 648 \text{ GB/day}$.
- **90-Day Raw Storage:** $648 \text{ GB} \times 90 \approx 58.3 \text{ TB}$.

#### 2. The Single-Table Dilemma
Serving both patterns from a single PostgreSQL table is unfeasible:
- Writing 125,000 rows/second requires continuously updating spatial indexes (e.g., PostGIS R-Tree or GiST). Spatial indexes cannot sustain 125,000 writes/sec due to heavy page re-balancing.
- Searching historical incident data over 58 TB of raw rows will contend directly with high-frequency spatial lookups for passenger matching.

#### 3. Dual-Path Architecture
- **Real-Time Spatial Matching Path (Hot Tier):** Route driver pings to **Redis using Geospatial Indexes (`GEOADD` / `GEORADIUS`)**. Only store the driver's *current latest position*. Keys expire if a ping is missed for 30 seconds. Redis easily sustains 125,000 updates/second in memory and answers proximity queries in $< 5\text{ ms}$.
- **Historical Audit Path (Cold Tier):** Buffer pings through Kafka and stream directly into an append-only columnar lakehouse format (**Apache Iceberg / Delta Lake on AWS S3**) or a specialized time-series engine (**TimescaleDB / ClickHouse**), partitioned by `date` and bucketed by `driver_id`. This allows rapid, cost-effective analytical scans for safety compliance.

</details>

---

## 2.5 How an Interviewer Will Probe This Topic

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
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">"How do you calculate storage growth and working set size?"</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold; text-align: center;">Level 2</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Sizing Trade-offs</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">"How do you handle a system with 99% reads and 1% hyper-writes?"</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold; text-align: center;">Level 3</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Distributed Failures</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">"How do you maintain p99 SLAs during cross-AZ network latency?"</td>
    </tr>
  </tbody>
</table>

### Level 1: Foundational Mechanics
> **Interviewer:** *"Walk me through how you determine whether an index fits in memory."*
- **Candidate Strategy:** Break down the B-Tree page structure. Explain that an index page in PostgreSQL is 8 KB (or 16 KB in MySQL InnoDB). Compute the number of distinct keys, multiply by average key width plus child page pointer bytes (typically 8 bytes), and add page header overhead. Demonstrate that you size the buffer pool to cover both the index and the active row pages to prevent random disk I/O.

### Level 2: Design Trade-offs & Structural Conflicts
> **Interviewer:** *"What architectural trade-offs emerge when the business demands strong consistency (ACID) and sub-10ms p99 read latency across three continents?"*
- **Candidate Strategy:** Cite the speed-of-light constraint. Network round trips between New York, Frankfurt, and Singapore take $\approx 150 - 200 \text{ ms}$. Strict synchronous multi-region writes (e.g., distributed consensus via Spanner or CockroachDB) cannot physically complete in sub-10ms if cross-region WAN consensus is in the synchronous write path. Explain that to achieve sub-10ms reads globally, you must either:
  1. Partition data strictly by geographic region (local writes, local reads).
  2. Adopt asynchronous cross-region replication (eventual consistency on reads, accepting replication lag).

### Level 3: Extreme Scale & Distributed Failure
> **Interviewer:** *"Your system experiences severe p99 latency degradation every day at 14:00. CPU, memory, and disk IOPS are all below 40% capacity. How do you diagnose the root cause from a data requirements perspective?"*
- **Candidate Strategy:** Point to concurrency serialization and lock queues. Explain that under-utilized hardware with spiking latency indicates **lock contention or connection pool exhaustion**. Common culprits:
  1. A daily analytical report or batch job acquiring shared table locks (`ACCESS SHARE`) that conflict with DDL or write locks.
  2. A hot-spot key where thousands of sessions serialize behind a single mutex or transaction row lock.
  3. Connection pool saturation where queries spend 90% of their lifespan waiting for an available database connection thread rather than executing on the CPU.

---

## 2.6 Mock Interview Dialogue

**Setting:** Technical interview for a Lead Cloud Data Architect position.  
**Interviewer:** Director of Enterprise Data Engineering.  
**Candidate:** Senior Data Architect.

**Interviewer:** *"A product manager tells you: 'We want to log every user click, hover, and interaction on our web platform to analyze user behavior.' What is your process for modeling this?"*

**Candidate:** *"Before drawing any tables or schemas, I quantify the operational vectors. I ask three critical questions: First, what is the ingestion throughput at peak hours? Second, what is the query SLA—is this powering real-time personalization during the user's active session, or is it fed into nightly machine learning training? Third, what is the data retention window?"*

**Interviewer:** *"Let's say peak ingress is 50,000 events per second. The data science team needs to query it within 5 minutes of occurrence, and marketing wants 1 year of retention."*

**Candidate:** *"At 50,000 events/second, that is 4.3 billion events per day. If each JSON payload averages 200 bytes, we are ingesting 860 GB of raw uncompressed telemetry daily, or roughly 315 TB annually. This access profile immediately eliminates traditional single-node relational databases like MySQL or PostgreSQL—B-Tree index rebalancing on 50,000 inserts/sec would overwhelm the storage engine."*

**Interviewer:** *"How would you architect the model then?"*

**Candidate:** *"I would apply an append-only time-series/columnar model. Events stream into Kafka, which acts as the durable shock absorber. From Kafka, an ingestion engine writes compressed Parquet files directly into object storage (Amazon S3) using an Apache Iceberg table format, partitioned by `event_date` and bucketed by `session_id`. For the 5-minute query requirement, we can query Iceberg via ClickHouse or Trino using vectorized columnar execution. This satisfies the 5-minute SLA, eliminates transactional lock contention, and keeps long-term storage costs at commodity S3 pricing."*

---

## 2.7 Chapter 2 Self-Check Quiz

#### Question 1
Why is sizing database RAM strictly based on the total on-disk table volume considered an architectural mistake?
- [ ] A) RAM is cheaper than SSD storage, so you should always allocate 2x total storage.
- [ ] B) In most enterprise workloads, only a fraction of historical data (the active working set) is actively queried; over-provisioning RAM to match multi-terabyte cold historical data wastefully inflates cloud infrastructure costs.
- [ ] C) Database engines cannot address more than 64 GB of RAM simultaneously.
- [ ] D) Operating systems automatically compress tables in RAM by 90%.

#### Question 2
If a system processes an average of 5,000 writes/second with an average record size of 1 KB, what is the approximate raw daily uncompressed data volume generated?
- [ ] A) 43.2 GB
- [ ] B) 128.5 GB
- [ ] C) 432 GB
- [ ] D) 1.2 TB

#### Question 3
An application requires a 99.99% availability SLA. What is the maximum allowable cumulative unplanned downtime per year?
- [ ] A) Approximately 8.76 hours
- [ ] B) Approximately 52.6 minutes
- [ ] C) Approximately 5 minutes
- [ ] D) Exactly 0 seconds

#### Question 4
In an e-commerce platform with a 100:1 read-to-write ratio, which modeling and physical design strategy is most effective?
- [ ] A) Eliminate all secondary indexes to maximize write ingestion throughput.
- [ ] B) Avoid table normalization and store all data as un-indexed raw JSON blobs.
- [ ] C) Maintain a normalized logical model for transactional consistency while creating covering indexes, read-replicas, and caching layers for hot read paths.
- [ ] D) Use synchronous distributed two-phase commits across multiple cloud regions for every read.

#### Question 5
What distinguishes Recovery Point Objective (RPO) from Recovery Time Objective (RTO)?
- [ ] A) RPO measures allowable data loss in time, while RTO measures allowable system downtime.
- [ ] B) RPO measures server reboot duration, while RTO measures network packet transit time.
- [ ] C) RPO is applicable only to NoSQL databases, while RTO is applicable only to relational databases.
- [ ] D) RPO and RTO are identical metrics defined by ANSI.

---

### Quiz Answers & Detailed Explanations

<details>
<summary>Click to view quiz answers</summary>

- **Question 1: B.** Provisioning RAM to match the total storage of multi-terabyte databases is cost-prohibitive. Systems adhere to the Pareto principle (80/20 rule); architects size RAM to encompass the active working set (frequently queried rows plus their indexes) to maintain high cache-hit ratios.
- **Question 2: C.** Calculation: $5,000 \text{ writes/sec} \times 1,000 \text{ bytes} = 5,000,000 \text{ bytes/sec} = 5 \text{ MB/sec}$. Daily volume: $5 \text{ MB/sec} \times 86,400 \text{ seconds/day} = 432,000 \text{ MB} = 432 \text{ GB/day}$.
- **Question 3: B.** Calculation: 1 year has 8,760 hours (525,600 minutes). An availability of 99.99% ("four nines") allows $100\% - 99.99\% = 0.01\%$ downtime: $525,600 \text{ minutes} \times 0.0001 = 52.56 \text{ minutes/year}$.
- **Question 4: C.** A 100:1 read-to-write ratio means 99% of database operations are reads. Investing write overhead into maintaining covering B-Tree indexes and materialized cache layers pays massive dividends by eliminating expensive table scans on read queries.
- **Question 5: A.** RPO defines the maximum tolerable age of unrecoverable data following a disaster (e.g., losing up to 5 minutes of data). RTO defines how quickly infrastructure must be restored to service following an outage.

</details>

---

## 2.8 Chapter Summary & Revision Toolkit

### Core Architectural Principles
1. **Model for Access Dynamics, Not Static UI:** Wireframes represent UI layout; data models must solve for query predicates, join frequencies, and concurrency bottlenecks.
2. **Size the Working Set, Not Just Storage:** Low latency is governed by keeping hot rows and indexes resident in RAM.
3. **Decouple Asymmetric Workloads:** Never force high-concurrency contention (flash sales, high-frequency telemetry) into traditional relational row-locking paths when in-memory or append-only queues can absorb the shock.

### Common Mistakes
- **The "Average Latency" Trap:** Quoting mean latency while ignoring p99 and p99.9 tail spikes that degrade user experience.
- **Underestimating Index Overhead:** Calculating storage needs based purely on raw row bytes without factoring in that secondary indexes often consume 50% to 150% more space than the raw heap.
- **Ignoring Compounding Growth:** Sizing storage for "Day 1" without calculating 3-year compounding growth and backup replication costs.

<table style="border-collapse: collapse; width: 100%; border: 1px solid #000000; margin: 16px 0;">
  <thead>
    <tr>
      <th colspan="2" style="border: 1px solid #000000; padding: 8px 12px; background-color: #f2f2f2; text-align: center; font-weight: bold;">QUICK REVISION CHEAT SHEET</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Daily Ingestion</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">Rows/Sec x Record Size (Bytes) x 86,400 = Daily Bytes.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Working Set</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">~15-20% active hot data + associated indexes; must fit in Buffer Pool RAM.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">99.99% SLA</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">52.6 minutes allowable unplanned downtime per year.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Read-Heavy</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">100:1 ratio -&gt; Covering indexes, read replicas, Redis caching.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">Write-Heavy</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">1:10 ratio -&gt; Append-only, LSM engines, minimize secondary B-Tree indexes.</td>
    </tr>
    <tr>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top; font-weight: bold;">RPO vs RTO</td>
      <td style="border: 1px solid #000000; padding: 8px 12px; vertical-align: top;">RPO = Maximum lost data (time); RTO = Maximum downtime duration.</td>
    </tr>
  </tbody>
</table>
