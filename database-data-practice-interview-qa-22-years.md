# Interview Q&A for a Senior Database / Data Practice Professional (22 Years)

Model answers with plain grayscale, solid-line diagrams (Mermaid `neutral` theme, no colors, no dashed lines). Written for someone positioned as a **data architect and practice leader**: code understanding, refactoring, bottleneck analysis, migration and solution architecture, not a pure DBA.

> **Viewing tip:** Diagrams render in GitHub, GitLab, Obsidian, VS Code (Mermaid Markdown preview extension) and most Markdown tools.

> **How to use:** Do not memorise the answers word for word. For each question, learn the **shape** of the answer (the diagram), the **trade-offs**, and **one story from your own experience**. At 22 years, interviewers listen for judgement, not definitions.

---

## Contents

1. [Positioning and Answer Framework](#1-positioning-and-answer-framework)
2. [Data Modelling](#2-data-modelling)
3. [SQL, PL/SQL and Query Tuning](#3-sql-plsql-and-query-tuning)
4. [Transactions, Concurrency and Locking](#4-transactions-concurrency-and-locking)
5. [Oracle Architecture](#5-oracle-architecture)
6. [PostgreSQL and SQL Server Essentials](#6-postgresql-and-sql-server-essentials)
7. [NoSQL: MongoDB, DynamoDB, Cassandra](#7-nosql)
8. [High Availability, DR and Backup](#8-high-availability-dr-and-backup)
9. [Performance Tuning Methodology](#9-performance-tuning-methodology)
10. [Cloud Databases and Architecture Selection](#10-cloud-databases-and-architecture-selection)
11. [Database Migration and Modernisation](#11-database-migration-and-modernisation)
12. [Data Integration: ETL, ELT, CDC, Streaming](#12-data-integration)
13. [Warehouse, Lakehouse, Spark and Databricks](#13-warehouse-lakehouse-spark-and-databricks)
14. [Data Governance, Quality, Security and Privacy](#14-data-governance-quality-security-and-privacy)
15. [Modern Data Architecture Patterns](#15-modern-data-architecture-patterns)
16. [DataOps, Observability and FinOps](#16-dataops-observability-and-finops)
17. [AI and Data: GenAI, Vectors, RAG](#17-ai-and-data)
18. [Data Practice Leadership](#18-data-practice-leadership)
19. [Scenario and Case-Study Questions](#19-scenario-and-case-study-questions)
20. [Behavioural Questions and Your Story Bank](#20-behavioural-questions-and-your-story-bank)
21. [Questions to Ask the Interviewer](#21-questions-to-ask-the-interviewer)
22. [Last-Minute Revision Sheet](#22-last-minute-revision-sheet)

---

<a id="1-positioning-and-answer-framework"></a>
## 1. Positioning and Answer Framework

### 1.1 The Data Lifecycle You Should Be Able to Talk Through "Right From Modelling To ..."

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Model<br/>conceptual, logical,<br/>physical"] --> B["Store<br/>OLTP, NoSQL,<br/>warehouse, lake"]
    B --> C["Integrate<br/>ETL, ELT, CDC,<br/>streaming"]
    C --> D["Process and Serve<br/>SQL, Spark,<br/>APIs, BI"]
    D --> E["Govern and Secure<br/>quality, lineage,<br/>privacy, access"]
    E --> F["Operate<br/>HA, DR, monitoring,<br/>FinOps, DataOps"]
    F --> G["Evolve<br/>migration, modernisation,<br/>AI-ready data"]
```

### 1.2 Your Positioning Pyramid

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    L1["Business outcomes<br/>cost, risk, speed, compliance"]
    L2["Solution architecture<br/>migration, modernisation, platform design"]
    L3["Engineering depth<br/>PL/SQL, performance, code analysis, refactoring"]
    L4["Leadership<br/>practice building, pre-sales, teams, delivery quality"]
    L1 --> L2
    L2 --> L3
    L3 --> L4
```

**One-minute introduction (template)**

"I have 22 years in database and data engineering. I have led enterprise **database migrations (SQL Server to Oracle, on-premises and on cloud)**, a **GDPR archival programme**, and the **restructuring of an enterprise OLAP system**. My core strength is **understanding legacy code, finding bottlenecks, refactoring and designing target architecture**. I hold the **OCI Migration Architect Professional** and **Databricks Data Engineer Associate** certifications, and I have recently used **AI-assisted tools** for application discovery and reverse engineering. I am looking to bring that experience into a [product / platform / data CoE] role where I own architecture over the long term."

### 1.3 Answer Framework for Any Technical Question

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S1["1. Define<br/>one sentence"] --> S2["2. Explain<br/>how it works"]
    S2 --> S3["3. Trade-offs<br/>when yes, when no"]
    S3 --> S4["4. Example<br/>from your experience"]
    S4 --> S5["5. Risks and<br/>what you would check"]
```

### 1.4 Answer Framework for Design / Scenario Questions

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    D1["Clarify: users, volume, latency,<br/>consistency, budget, compliance"] --> D2["State assumptions and NFRs<br/>RPO, RTO, throughput, growth"]
    D2 --> D3["Draw the high-level architecture"]
    D3 --> D4["Go deep on data model and key choices"]
    D4 --> D5["Cover security, HA, DR, operations, cost"]
    D5 --> D6["Name risks and alternatives considered"]
```

---

<a id="2-data-modelling"></a>
## 2. Data Modelling

### 2.1 Three Levels of Modelling

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    C["Conceptual model<br/>entities and relationships<br/>business language"] --> L["Logical model<br/>attributes, keys, normalisation<br/>technology independent"]
    L --> P["Physical model<br/>tables, data types, indexes,<br/>partitions, storage"]
```

**Q1. Explain conceptual, logical and physical data models. Why separate them?**
- Conceptual: business entities and relationships, agreed with business owners. Logical: attributes, keys, cardinality, normalised, independent of DBMS. Physical: DBMS-specific implementation (data types, indexing, partitioning, tablespaces, denormalisation for performance).
- Separation lets business, architects and engineers agree at the right abstraction, and lets you change the physical design (for example Oracle to PostgreSQL) without redoing business semantics.
- *Senior add-on:* in migrations the logical model is the stable asset. Reverse-engineer it from legacy schema and code when documentation is missing.

**Q2. Explain normalisation and when you denormalise.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    N0["Unnormalised"] --> N1["1NF<br/>atomic values,<br/>no repeating groups"]
    N1 --> N2["2NF<br/>no partial dependency<br/>on part of a composite key"]
    N2 --> N3["3NF<br/>no transitive dependency<br/>non-key depends only on key"]
    N3 --> BC["BCNF<br/>every determinant<br/>is a candidate key"]
```

- Normalise OLTP to reduce redundancy and update anomalies (insert, update, delete).
- Denormalise deliberately for read performance: analytics, reporting, document stores, pre-computed aggregates, reducing joins on hot paths.
- Cost of denormalisation: data duplication and consistency maintenance (triggers, ETL, application logic).
- *Rule I use:* normalise to 3NF first, then denormalise only where measurements show a problem.

**Q3. Explain dimensional modelling (Kimball). What is a star schema?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    DD["Dim_Date"] --- F["Fact_Sales<br/>grain: one row per order line<br/>measures: qty, amount, discount<br/>keys: date, customer, product, store"]
    DC["Dim_Customer"] --- F
    DP["Dim_Product"] --- F
    DS["Dim_Store"] --- F
```

- **Fact table:** measurable events at a declared **grain**. **Dimension tables:** descriptive context (who, what, where, when).
- Fact types: transaction, periodic snapshot, accumulating snapshot, factless fact.
- **Conformed dimensions** (shared across facts) enable enterprise-wide analysis. **Surrogate keys** decouple the warehouse from source key changes.
- Star (denormalised dimensions) is fastest for BI. Snowflake normalises dimensions: less storage, more joins.
- *Always start with the grain.* Most modelling errors are mixed-grain facts.

**Q4. Explain Slowly Changing Dimensions.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    CH["Customer city changes<br/>Pune to Mumbai"]
    CH --> T1["Type 1: overwrite<br/>no history"]
    CH --> T2["Type 2: add new row<br/>with start date, end date, current flag<br/>full history"]
    CH --> T3["Type 3: add previous_city column<br/>limited history"]
    CH --> T6["Type 6: hybrid of 1, 2 and 3"]
```

- Type 2 is the default for audit-grade history. Implement with `MERGE` (or Delta `MERGE INTO`) comparing a row hash.
- Pitfall: late-arriving dimension data and fact rows that must point to the correct historical dimension version.

**Q5. Kimball vs Inmon vs Data Vault: how do you choose?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph KIM["Kimball (bottom-up)"]
        K1["Source"] --> K2["Staging"] --> K3["Star-schema marts<br/>conformed dimensions"]
    end
    subgraph INM["Inmon (top-down)"]
        I1["Source"] --> I2["Normalised enterprise DW (3NF)"] --> I3["Departmental marts"]
    end
    subgraph DV["Data Vault 2.0"]
        V1["Source"] --> V2["Raw Vault<br/>hubs, links, satellites"] --> V3["Business Vault"] --> V4["Information marts"]
    end
```

| | Kimball | Inmon | Data Vault |
|---|---|---|---|
| Speed to first value | Fast | Slow | Medium |
| Handles source change | Moderate | Moderate | Excellent |
| Auditability | Moderate | Good | Excellent |
| Best for | BI-centric, clear business process | Single enterprise truth, heavy governance | Many changing sources, regulated, long-lived EDW |

**Q6. Explain Data Vault in a minute.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SA["Satellite: Customer details<br/>history, load date, source"] --- H1["Hub: Customer<br/>business key"]
    H1 --- LK["Link: Customer-Order<br/>relationship"]
    LK --- H2["Hub: Order<br/>business key"]
    H2 --- SB["Satellite: Order details"]
```

- **Hubs** = business keys. **Links** = relationships. **Satellites** = descriptive attributes with history.
- Insert-only, parallel loadable, easy to add new sources. Downside: many joins, so you still build star marts on top.

**Q7. How do you model for NoSQL (MongoDB, DynamoDB)?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    RD["Relational: start from entities,<br/>design queries later"] --> X["Opposite approach"]
    ND["NoSQL: start from access patterns,<br/>design data to serve them"] --> X
```

- MongoDB: **embed** when data is read together and bounded (order with line items). **Reference** when data is large, shared or changes independently. Avoid unbounded arrays.
- DynamoDB: list access patterns, choose partition and sort keys, use GSIs, consider single-table design with composite keys.
- Trade-off: you gain read speed and scale and lose ad hoc query flexibility and easy joins.

**Q8. Natural vs surrogate keys? UUID vs sequence?**
- Surrogate: stable, small, decoupled from business change. Natural keys can change and are often wide or composite.
- Sequences: compact and index-friendly but need coordination. UUIDs: unique without coordination (good for distributed systems and merging), but random UUIDs cause index fragmentation. Time-ordered IDs (UUIDv7, ULID) give the best of both.
- Always keep a unique constraint on the natural key.

**Q9. How do you model hierarchical or graph data in a relational database?**
- Adjacency list (parent_id) with recursive CTE (`CONNECT BY` in Oracle), materialised path, nested sets, closure table. Use a graph database (Neptune, Neo4j) when relationship traversal depth and speed are the main workload.

**Q10. How do you manage and evolve data models over time?**
- Version-controlled DDL, migration tools (Flyway, Liquibase), backward-compatible changes (expand then contract), data contracts for downstream consumers, schema registry for events, and a documented model in a tool (ER/Studio, erwin, dbdiagram, SQL Developer Data Modeler).

---

<a id="3-sql-plsql-and-query-tuning"></a>
## 3. SQL, PL/SQL and Query Tuning

### 3.1 Logical Processing Order of a SQL Query

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["FROM and JOINs"] --> B["WHERE"] --> C["GROUP BY"] --> D["HAVING"] --> E["SELECT<br/>window functions"] --> F["DISTINCT"] --> G["ORDER BY"] --> H["LIMIT / FETCH"]
```

**Q11. How does a database execute a query?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    Q["SQL text"] --> P["Parser<br/>syntax and semantics"] --> O["Optimizer<br/>statistics, cost model,<br/>chooses plan"] --> E["Executor<br/>runs plan operators"] --> R["Result"]
    ST["Table and index statistics"] --> O
```

- The optimizer chooses join order, join method (nested loop, hash, merge), access path (index vs full scan) using **statistics**. Stale statistics are the #1 cause of bad plans.
- *Read plans:* estimated rows vs actual rows. A large mismatch points to the root cause.

**Q12. Explain index types and when an index is not used.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    IX["Index types"]
    IX --> B["B-tree<br/>default, range and equality"]
    IX --> BM["Bitmap (Oracle)<br/>low cardinality, read-mostly, DW"]
    IX --> H["Hash<br/>equality only"]
    IX --> FB["Function-based<br/>indexes an expression"]
    IX --> CO["Composite and covering<br/>multi-column, INCLUDE columns"]
    IX --> PI["Partial / filtered<br/>subset of rows"]
    IX --> SP["GIN, GiST, BRIN (PostgreSQL)<br/>JSON, text, geo, huge ordered tables"]
```

Index ignored because: function on the column (`WHERE UPPER(name)=...`), implicit data type conversion, leading wildcard `LIKE '%x'`, low selectivity (full scan is cheaper), stale statistics, wrong column order in a composite index, `OR` conditions, or `NOT IN` / `<>` patterns.

**Q13. Compare nested loop, hash join and merge join.**

| Join | Best when | Notes |
|---|---|---|
| Nested loop | Small outer set, indexed inner | Low latency for OLTP |
| Hash join | Large unsorted sets, equality joins | Needs memory, good for DW |
| Sort-merge | Already sorted or non-equality joins | Sort cost can dominate |

**Q14. How do you tune a slow SQL statement? (Your 8-step answer)**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    T1["1. Reproduce and measure<br/>elapsed time, rows, bind values"] --> T2["2. Get actual plan<br/>EXPLAIN ANALYZE or SQL Monitor"]
    T2 --> T3["3. Compare estimated and actual rows"]
    T3 --> T4["4. Check statistics, histograms"]
    T4 --> T5["5. Check indexes and access paths"]
    T5 --> T6["6. Rewrite SQL<br/>remove functions, row-by-row logic,<br/>push filters early"]
    T6 --> T7["7. Consider partitioning, caching,<br/>materialised views"]
    T7 --> T8["8. Validate, regression test,<br/>lock plan with baseline if needed"]
```

**Q15. PL/SQL: what makes code slow and how do you fix it?**
- **Row-by-row processing** ("slow-by-slow") with loops, and context switches between PL/SQL and SQL engines. Fix: set-based SQL, `BULK COLLECT` and `FORALL`, `MERGE`.
- Functions called per row in SQL, unnecessary commits inside loops, dynamic SQL without bind variables (hard parsing), excessive triggers, missing indexes on foreign keys, large `IN` lists, unbounded cursors.
- Tools: `DBMS_PROFILER` / hierarchical profiler, `DBMS_APPLICATION_INFO`, SQL trace and TKPROF, AWR and ASH.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph SLOW["Row-by-row"]
        S1["Loop over 1M rows"] --> S2["1M context switches<br/>1M single-row DML"]
    end
    subgraph FAST["Bulk / set-based"]
        F1["BULK COLLECT in batches<br/>or single MERGE"] --> F2["FORALL batch DML<br/>few context switches"]
    end
    SLOW --> FAST
```

**Q16. Explain window functions, CTEs and when you use them.**
- Window functions (`ROW_NUMBER`, `RANK`, `LAG`, `LEAD`, `SUM() OVER`) compute across related rows without collapsing them: de-duplication, running totals, top-N per group, sessionisation.
- CTEs improve readability and enable recursion. In older PostgreSQL versions CTEs were optimisation fences, check the version.

**Q17. Explain partitioning. Which types and why?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    T["Large table"] --> R["Range<br/>by date"]
    T --> L["List<br/>by region"]
    T --> H["Hash<br/>even spread"]
    T --> C["Composite<br/>range plus hash"]
    R --> P1["P_2026_01"]
    R --> P2["P_2026_02"]
    R --> P3["P_2026_03"]
```

- Benefits: **partition pruning**, faster maintenance (drop or archive a partition instantly), parallelism, lower contention. Fits archival and GDPR retention use cases (drop old partitions).
- Pitfalls: partition key must match query predicates, too many small partitions, global index maintenance on partition drop.

**Q18. What are materialised views and when do you use them?**
- Stored query results refreshed on demand or schedule (complete, fast refresh with logs, on-commit). Use for expensive aggregates or remote data. Trade-off: staleness vs speed, refresh cost.

---

<a id="4-transactions-concurrency-and-locking"></a>
## 4. Transactions, Concurrency and Locking

**Q19. Explain ACID with an example.**
- Transfer 100 from account A to B: Atomicity (both updates or neither), Consistency (constraints hold, total unchanged), Isolation (concurrent transfers do not see half-done state), Durability (after commit, survives crash because redo or WAL is on disk).

**Q20. Explain isolation levels and anomalies.**

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| Read uncommitted | Possible | Possible | Possible |
| Read committed | No | Possible | Possible |
| Repeatable read | No | No | Possible (not in PostgreSQL snapshot) |
| Serializable | No | No | No |

- Oracle: read committed (default) and serializable plus read-only. PostgreSQL: read committed (default), repeatable read (snapshot isolation), serializable (SSI). SQL Server: read committed by default (locking) with optional snapshot isolation (RCSI).
- *Migration relevance:* moving from SQL Server (readers block writers under default locking) to Oracle (readers never block writers) changes concurrency behaviour and often removes blocking, but also changes application assumptions.

**Q21. How does MVCC work?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    W["Writer updates row"] --> NV["New row version created<br/>(PostgreSQL: new tuple,<br/>Oracle: old value to undo)"]
    R["Reader starts with a snapshot"] --> OV["Reads the version that was<br/>committed at snapshot time"]
    NV --> CL["Cleanup of old versions<br/>PostgreSQL: VACUUM<br/>Oracle: undo retention"]
```

- Readers do not block writers and writers do not block readers.
- Oracle: undo segments, `ORA-01555 snapshot too old` if undo is overwritten. PostgreSQL: dead tuples, bloat, autovacuum tuning.

**Q22. How do you diagnose and prevent deadlocks and blocking?**
- Detect: Oracle `V$LOCK`, `DBA_BLOCKERS`, ASH; PostgreSQL `pg_locks`, `pg_stat_activity`; SQL Server `sys.dm_tran_locks`, deadlock graphs.
- Prevent: access objects in a consistent order, keep transactions short, index foreign keys, avoid user interaction inside transactions, use optimistic locking (version column) where suitable, `SELECT ... FOR UPDATE SKIP LOCKED` for queues.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    T1["Transaction 1<br/>holds lock on A"] -->|"waits for B"| T2["Transaction 2<br/>holds lock on B"]
    T2 -->|"waits for A"| T1
```

**Q23. Optimistic vs pessimistic locking?**
- Pessimistic: lock rows up front (`FOR UPDATE`), good for high contention. Optimistic: read without locks, check a version at update time, retry on conflict, good for low contention and web apps.

**Q24. Distributed transactions: 2PC vs Saga?**
- 2PC (two-phase commit): coordinator asks all participants to prepare then commit. Strong consistency, but blocking and poor availability across services.
- Saga: sequence of local transactions with compensating actions on failure. Eventual consistency, suited to microservices. Use outbox pattern for reliable events.

---

<a id="5-oracle-architecture"></a>
## 5. Oracle Architecture

### 5.1 Instance and Database

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph INST["Oracle Instance (memory plus processes)"]
        subgraph SGA["SGA (shared memory)"]
            BC["Database buffer cache"]
            SP["Shared pool<br/>library cache, dictionary cache"]
            LB["Redo log buffer"]
            LP["Large pool, Java pool"]
        end
        PGA["PGA per server process<br/>sort and hash work areas"]
        subgraph BG["Background processes"]
            DBW["DBWn writes dirty blocks"]
            LGW["LGWR writes redo"]
            CK["CKPT checkpoints"]
            SM["SMON, PMON recovery and cleanup"]
            AR["ARCn archives redo"]
        end
    end
    subgraph DB["Database (files on disk / ASM)"]
        DF[("Datafiles")]
        RL[("Online redo logs")]
        CF[("Control files")]
        AL[("Archived redo logs")]
        UN[("Undo tablespace")]
    end
    BC --- DBW --- DF
    LB --- LGW --- RL
    AR --- AL
```

**Q25. What happens when you COMMIT in Oracle?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    U["UPDATE<br/>change in buffer cache,<br/>redo in log buffer,<br/>before image in undo"] --> C["COMMIT"] --> L["LGWR writes redo to disk<br/>(log file sync)"] --> A["Commit acknowledged"]
    A --> D["DBWn writes dirty blocks later<br/>(lazy write, checkpoint)"]
```

- Durability comes from **redo**, not from writing data blocks. That is why a high `log file sync` wait signals slow redo storage or too-frequent commits.

**Q26. Redo vs undo?**
- Redo: records changes for **recovery** (roll forward, Data Guard, GoldenGate mining). Undo: stores before-images for **rollback and read consistency**.

**Q27. Explain Oracle RAC and Data Guard.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph RAC["RAC: scale and local HA"]
        N1["Instance 1<br/>Node 1"] --- IC["Private interconnect<br/>Cache Fusion"]
        N2["Instance 2<br/>Node 2"] --- IC
        N1 --- SD[("Shared storage (ASM)")]
        N2 --- SD
    end
    subgraph DG["Data Guard: DR and data protection"]
        PR[("Primary")] -->|"redo shipping"| SB[("Physical standby<br/>redo apply")]
    end
    RAC --> DG
```

- RAC: multiple instances on one database, protects against node failure, horizontal scaling for suitable workloads. Does **not** protect against storage or site loss.
- Data Guard: standby databases; modes **Maximum Performance** (async), **Maximum Availability** (sync with fallback), **Maximum Protection** (sync, no data loss, primary halts). **Active Data Guard** allows read-only use of the standby. Fast-Start Failover with an observer automates failover.

**Q28. Explain multitenant (CDB / PDB).**
- One container database with many pluggable databases, shared background processes and memory. Benefits: consolidation, fast clone, unplug and plug for upgrades and migrations, per-PDB resource management.

**Q29. Backup and recovery in Oracle?**
- RMAN: full, incremental level 0 and 1 (block change tracking), archived log backup, backup validation, point-in-time recovery, restore to a new host. Flashback technologies (Flashback Query, Table, Database) for logical errors.
- Always **test restores**. A backup that has never been restored is an assumption.

**Q30. Oracle performance diagnostics toolkit?**
- AWR (history), ASH (active sessions), ADDM (recommendations), SQL Monitor, SQL Trace plus TKPROF, `V$` views (`V$SESSION`, `V$SQL`, `V$SYSTEM_EVENT`), wait interface (db file sequential read, log file sync, enq: TX contention, latch/mutex waits).
- Plan stability: SQL Plan Management baselines, SQL profiles, histograms, adaptive plans.

**Q31. Bind variables and cursor sharing?**
- Bind variables allow reuse of the parsed statement (soft parse), reduce shared pool pressure and protect from SQL injection. Literals cause hard parses. Caveat: bind peeking can create a plan good for one value and bad for another (adaptive cursor sharing helps).

---

<a id="6-postgresql-and-sql-server-essentials"></a>
## 6. PostgreSQL and SQL Server Essentials

### 6.1 PostgreSQL Architecture

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    CL["Client connections<br/>(pooler: PgBouncer / RDS Proxy)"] --> PM["Postmaster"]
    PM --> BE["Backend process per connection"]
    BE --> SB["Shared buffers"]
    BE --> WB["WAL buffers"]
    WB --> WAL[("WAL files")]
    SB --> BW["Background writer and checkpointer"] --> DF[("Data files")]
    PM --> AV["Autovacuum workers"]
    PM --> WS["WAL sender"] --> RP[("Replica")]
    PM --> AR["Archiver"] --> BK[("Backup and PITR store")]
```

**Q32. Why is VACUUM needed in PostgreSQL?**
- Updates and deletes leave dead tuples (MVCC). VACUUM reclaims space for reuse, updates the visibility map and freezes old transaction IDs to prevent **transaction ID wraparound**. Without it: bloat, slow queries, and eventually forced shutdown protection.
- Tuning: autovacuum thresholds per table, `autovacuum_vacuum_cost_limit`, avoid long-running transactions that hold back cleanup, monitor with `pg_stat_user_tables` and bloat queries.

**Q33. PostgreSQL replication options?**
- Streaming (physical) replication: byte-level WAL, replicas are read-only copies, used for HA. Logical replication: publish and subscribe at table level, supports major-version upgrades and selective replication. Synchronous vs asynchronous (`synchronous_commit`).

**Q34. PostgreSQL tuning basics?**
- `shared_buffers` (about 25 percent of RAM as a start), `work_mem` (per sort/hash operation, careful with concurrency), `maintenance_work_mem`, `effective_cache_size`, checkpoint settings, `random_page_cost` for SSD, `pg_stat_statements`, `EXPLAIN (ANALYZE, BUFFERS)`, connection pooling.

**Q35. Key differences when moving from SQL Server to Oracle (from your migration experience).**

| Topic | SQL Server | Oracle |
|---|---|---|
| Default concurrency | Locking read committed (readers can block) | MVCC, readers never block writers |
| Code language | T-SQL | PL/SQL (packages, bulk operations) |
| Auto-increment | `IDENTITY` | Sequences / identity columns (12c+) |
| Empty string | Distinct from NULL | `''` is NULL |
| Temp tables | `#temp` (session) | Global temporary tables (structure permanent) |
| Result sets from procedures | Multiple result sets | `REF CURSOR` |
| Transactions | Autocommit common | Explicit commit, DDL auto-commits |
| Top-N | `TOP n` | `FETCH FIRST` / `ROWNUM` |
| Security model | Logins, users, schemas | Users equal schemas, roles, profiles |
| Dates | `datetime`, `datetime2` | `DATE` includes time, `TIMESTAMP` |
| Error handling | `TRY...CATCH` | `EXCEPTION` blocks |

- *Story to tell:* what broke first in your migrations (usually NULL vs empty string, transaction handling and result-set patterns), how you built test harnesses for row counts and checksums, and how you handled cutover.

---

<a id="7-nosql"></a>
## 7. NoSQL

### 7.1 NoSQL Families

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    NS["NoSQL"]
    NS --> KV["Key-value<br/>DynamoDB, Redis"]
    NS --> DO["Document<br/>MongoDB, Cosmos DB"]
    NS --> WC["Wide-column<br/>Cassandra, Bigtable"]
    NS --> GR["Graph<br/>Neo4j, Neptune"]
```

**Q36. When would you choose NoSQL over relational?**
- Choose NoSQL for: massive scale with known access patterns, flexible or evolving schema, low-latency key lookups, high write throughput, geographically distributed writes.
- Stay relational for: complex joins and ad hoc queries, multi-row ACID transactions, strong reporting needs, mature SQL ecosystem.
- *Mature answer:* polyglot persistence. Pick per workload, and be honest about operational cost of running several engines.

**Q37. MongoDB replication and failover (from your experience).**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["Application driver"] --> P["Primary<br/>accepts writes"]
    P -->|"oplog replication"| S1["Secondary 1"]
    P -->|"oplog replication"| S2["Secondary 2"]
    S1 --- HB["Heartbeats and elections<br/>(majority vote)"]
    S2 --- HB
    P --- HB
```

- Replica set: one primary, secondaries replay the **oplog**. If primary fails, an **election** picks a new primary (needs a majority, so use odd voters).
- **Write concern** (`w: majority`) and **read concern / read preference** control durability and consistency vs latency.
- Rollbacks can occur if writes were acknowledged only by the old primary (avoid with `w: majority`).

**Q38. How do you tune MongoDB?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    M1["Enable profiler or check slow query log"] --> M2["explain('executionStats')<br/>look for COLLSCAN,<br/>docs examined vs returned"]
    M2 --> M3["Add or fix index<br/>ESR rule: Equality, Sort, Range"]
    M3 --> M4["Use projections and covered queries"]
    M4 --> M5["Fix schema: avoid unbounded arrays,<br/>large documents, over-embedding"]
    M5 --> M6["Check working set vs RAM,<br/>connection pool, shard key if sharded"]
```

**Q39. Sharding: how do you choose a shard key?**
- Good key: high cardinality, even distribution, matches common query filters (avoids scatter-gather), not monotonically increasing (hot shard). Hashed keys spread writes evenly but lose range queries.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["App"] --> R["Router (mongos)"]
    R --> CS["Config servers<br/>chunk map"]
    R --> SH1[("Shard 1<br/>replica set")]
    R --> SH2[("Shard 2<br/>replica set")]
    R --> SH3[("Shard 3<br/>replica set")]
```

**Q40. DynamoDB: partitions, hot keys and capacity?**
- Data is distributed by hashing the partition key. A hot partition throttles even if table capacity is available. Use high-cardinality keys, write sharding suffixes if needed, on-demand mode for unpredictable load, DAX for read-heavy hot items, avoid `Scan`.

**Q41. Explain CAP and PACELC.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    PQ{"Is there a network<br/>partition?"}
    PQ -->|"Yes"| CA{"Choose"}
    CA -->|"Consistency"| CPX["CP: refuse some requests<br/>to stay correct"]
    CA -->|"Availability"| APX["AP: respond,<br/>data may be stale"]
    PQ -->|"No (normal operation)"| EL{"Choose"}
    EL -->|"Latency"| LAT["Faster, weaker consistency"]
    EL -->|"Consistency"| CON["Stronger consistency, higher latency"]
```

- CAP is only about behaviour **during a partition**. PACELC adds the everyday trade-off between **latency and consistency**.

**Q42. Eventual consistency: how do you make an application safe on it?**
- Idempotent operations, read-your-writes via primary reads or session consistency, conflict resolution (last-writer-wins, vector clocks, CRDTs), versioned writes, compensating actions.

---

<a id="8-high-availability-dr-and-backup"></a>
## 8. High Availability, DR and Backup

**Q43. Define HA, DR, RPO and RTO. How do you design for them?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Last good data point"] -->|"RPO: data you can lose"| B["Failure"]
    B -->|"RTO: time to restore service"| C["Service restored"]
```

| Pattern | RPO | RTO | Cost | Example |
|---|---|---|---|---|
| Backup and restore | Hours | Hours | Low | Snapshots to another Region |
| Pilot light | Minutes | Tens of minutes | Low to medium | Replica running small, scale on failover |
| Warm standby | Seconds to minutes | Minutes | Medium | Data Guard standby, Aurora Global DB |
| Active-active | Near zero | Near zero | High | Multi-Region distributed database |

- Start from **business criticality**: classify applications (Tier 1 to 4) and map each tier to a pattern. Not everything needs active-active.

**Q44. HA topologies for a database.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph REG1["Region 1"]
        subgraph AZ1["AZ 1"]
            P[("Primary")]
        end
        subgraph AZ2["AZ 2"]
            S[("Sync standby<br/>HA, automatic failover")]
        end
    end
    subgraph REG2["Region 2"]
        D[("Async DR replica")]
    end
    P -->|"synchronous"| S
    P -->|"asynchronous"| D
    CL["Clients via DNS or listener"] --> P
```

**Q45. Backup strategy for a large critical database?**
- Full plus incremental (block-level), continuous log backup for point-in-time recovery, copies in a second location or Region (3-2-1 rule: 3 copies, 2 media types, 1 offsite/immutable), encryption, retention by policy (legal, GDPR), **regular restore tests**, documented runbooks, monitoring of backup success and duration.

**Q46. Split brain: what is it and how do you prevent it?**
- Two nodes both believe they are primary. Prevent with quorum (odd number of voters or a witness), fencing (STONITH), and consensus-based failover managers (Patroni with etcd, Data Guard observer).

**Q47. How do you test DR?**
- Scheduled failover drills with runbooks, measure real RTO and RPO, include application and network cutover, test failback, and record findings. Untested DR is a hope, not a plan.

---

<a id="9-performance-tuning-methodology"></a>
## 9. Performance Tuning Methodology

**Q48. "The system is slow." How do you approach it?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    P1["1. Define slow: which transaction,<br/>since when, how slow, who impacted"] --> P2["2. What changed?<br/>release, data volume, config, stats, infra"]
    P2 --> P3["3. Find where time goes<br/>app, network, database, storage"]
    P3 --> P4["4. Inside DB: top waits and top SQL<br/>(AWR/ASH, pg_stat_statements, DMVs)"]
    P4 --> P5["5. Fix the biggest contributor first"]
    P5 --> P6["6. Test in lower environment,<br/>change one thing at a time"]
    P6 --> P7["7. Verify, document, add monitoring<br/>and regression test"]
```

**Q49. Where can database bottlenecks hide?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["Application<br/>N+1 queries, no pooling,<br/>chatty calls"] --> NET["Network<br/>latency, round trips"] --> DBE["Database engine<br/>bad SQL, locks, parse,<br/>memory pressure"] --> STO["Storage<br/>IOPS, throughput, latency"]
    DBE --> CPU["CPU and memory<br/>sizing, swapping"]
```

- Classify: **CPU-bound**, **I/O-bound**, **memory-bound**, **lock/latch-bound**, **network-bound**. Use the wait interface or equivalent to decide instead of guessing.

**Q50. The N+1 problem and ORM pitfalls?**
- ORM loads a parent list, then fires one query per child. Fix with joins or batch fetching, eager loading where needed, and reviewing generated SQL. Also watch for `SELECT *`, missing pagination and implicit conversions.

**Q51. How do you size a database server or cloud instance?**
- Gather baseline: peak CPU, memory working set, IOPS and throughput, connections, data growth rate, and latency targets. Pick instance with headroom (typically 30 to 40 percent), choose storage by IOPS and latency, plan growth for 2 to 3 years, validate with load tests. In cloud, start right-sized and adjust using real metrics.

**Q52. Caching strategy: where and how?**
- Layers: application cache, Redis/ElastiCache (cache-aside, write-through), database buffer cache, materialised views, CDN. Define TTL and invalidation up front. Never cache without an invalidation story.

---

<a id="10-cloud-databases-and-architecture-selection"></a>
## 10. Cloud Databases and Architecture Selection

**Q53. Managed database vs self-managed on VMs?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph SELF["Self-managed on VM"]
        A1["You: OS, patching, backup,<br/>HA, tuning, scaling"]
    end
    subgraph MGD["Managed (RDS, Cloud SQL, Azure SQL)"]
        B1["Provider: hardware, OS, patching,<br/>backup, failover"]
        B2["You: schema, SQL, indexes,<br/>security, cost"]
    end
    subgraph SRV["Serverless (Aurora Serverless, DynamoDB)"]
        C1["Provider also handles scaling"]
        C2["You: data model and access patterns"]
    end
    SELF --> MGD --> SRV
```

- Self-managed when you need OS-level control, unsupported features or special licensing. Managed for lower operational burden and faster delivery. Serverless for spiky or unpredictable load.

**Q54. How do you choose a database for a new workload?**
- Questions I ask: access patterns, data shape, consistency needs, scale and growth, latency target, query flexibility, team skills, compliance, cost, and exit strategy (lock-in).

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    Q1{"Complex joins and<br/>ACID transactions?"} -->|"Yes"| REL["Relational<br/>Aurora / RDS / Azure SQL / Cloud SQL"]
    Q1 -->|"No"| Q2{"Known key-based<br/>access at huge scale?"}
    Q2 -->|"Yes"| KV["Key-value / wide-column<br/>DynamoDB, Cassandra"]
    Q2 -->|"No"| Q3{"Flexible JSON documents?"}
    Q3 -->|"Yes"| DOC["Document<br/>MongoDB, DocumentDB"]
    Q3 -->|"No"| Q4{"Analytics on large data?"}
    Q4 -->|"Yes"| AN["Warehouse or lakehouse<br/>Redshift, Snowflake, BigQuery, Databricks"]
    Q4 -->|"No"| Q5{"Relationship traversal<br/>or similarity search?"}
    Q5 -->|"Graph"| GR["Neptune, Neo4j"]
    Q5 -->|"Vector"| VC["pgvector, OpenSearch"]
```

**Q55. Aurora vs RDS vs DynamoDB: when each?**
- RDS: standard engines, Oracle and SQL Server support, lower cost for modest steady loads. Aurora: PostgreSQL/MySQL with higher throughput, fast failover, up to 15 readers, global database. DynamoDB: key-based access at any scale, serverless, single-digit ms, no joins.

**Q56. Multi-cloud and vendor lock-in: your view?**
- Lock-in is a spectrum. Open-standards engines (PostgreSQL, MySQL, Spark, Parquet, Delta/Iceberg) lower exit cost; proprietary services (DynamoDB, Spanner, Cosmos DB) give capability at the price of portability. Decide per workload, record the exit plan, and avoid multi-cloud for its own sake because it multiplies operational complexity.

**Q57. Cloud database security design?**
- Private subnets, no public endpoints, security groups, IAM and IAM database auth, encryption at rest (KMS) and in transit (TLS), secrets rotation, least-privilege roles, audit logs, data masking, network firewalls, and centralised monitoring.

**Q58. How do you control cloud database cost?**
- Right-size, reserved/savings plans for steady load, serverless for variable load, storage tiering, delete orphan snapshots, limit replicas, schedule dev/test shutdown, tag and allocate costs, track unit cost (cost per transaction or per TB).

---

<a id="11-database-migration-and-modernisation"></a>
## 11. Database Migration and Modernisation

### 11.1 Migration Lifecycle

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    M1["1. Discover<br/>inventory, dependencies,<br/>code analysis"] --> M2["2. Assess<br/>complexity, risk,<br/>strategy per app"]
    M2 --> M3["3. Design<br/>target architecture,<br/>conversion approach"]
    M3 --> M4["4. Convert and Build<br/>schema, code, data movement"]
    M4 --> M5["5. Test<br/>functional, data, performance,<br/>security, DR"]
    M5 --> M6["6. Cutover<br/>rehearse, run, validate"]
    M6 --> M7["7. Stabilise and Optimise<br/>hypercare, tuning, decommission"]
```

**Q59. Walk me through a database migration you led (use your SQL Server to Oracle example).**
- Structure: **context** (why migrate, scale, constraints), **approach** (assessment, conversion, data migration, testing), **challenges** (differences in NULL handling, transactions, result sets, performance), **cutover** (rehearsals, rollback plan, validation), **results** (downtime, defects, performance, cost), **lessons**.
- Mention both on-premises and cloud variants and what changed (network, connectivity, licensing, backup, monitoring).

**Q60. The 7 Rs of migration. Which would you pick for Oracle to PostgreSQL?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    R["Migration strategies"]
    R --> R1["Rehost<br/>lift and shift"]
    R --> R2["Replatform<br/>same engine, managed service"]
    R --> R3["Refactor<br/>change engine or architecture"]
    R --> R4["Repurchase<br/>move to SaaS"]
    R --> R5["Retire"]
    R --> R6["Retain"]
    R --> R7["Relocate"]
```

- Oracle to PostgreSQL is **refactor**: licence savings and cloud-native benefits, but needs code conversion (PL/SQL packages, sequences, hierarchical queries, `ROWNUM`, `NVL`, outer join syntax, `MERGE`, autonomous transactions), thorough testing and performance re-tuning. Oracle to RDS Oracle is **replatform** (lower risk, no licence saving unless BYOL changes).
- Decision inputs: licence cost, code volume and complexity (count objects by complexity bucket), Oracle-specific features used (RAC, partitioning, Advanced Queuing, Spatial, Text), team skills, timeline, risk appetite.

**Q61. How do you estimate a migration?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    I["Inventory objects<br/>tables, packages, procedures,<br/>views, jobs, triggers"] --> C["Classify complexity<br/>simple, medium, complex"]
    C --> E["Effort per class<br/>from benchmarks and pilot"]
    E --> A["Add testing, data validation,<br/>performance tuning, cutover,<br/>project management"]
    A --> B["Apply risk buffer and<br/>confirm with pilot on a slice"]
```

**Q62. Minimal-downtime data migration: how?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRC[("Source DB")] --> FL["Initial full load"] --> TGT[("Target DB")]
    SRC --> CDC["Continuous CDC<br/>log-based capture"] --> TGT
    TGT --> VAL["Validate counts, checksums,<br/>sampled rows"]
    VAL --> CUT["Freeze writes, drain CDC,<br/>switch application, keep rollback path"]
```

- Tools: AWS DMS, Oracle GoldenGate, Debezium, Data Pump for bulk, native logical replication.

**Q63. How do you ensure data integrity after migration?**
- Row counts, checksums or hash comparison per table or partition, aggregate reconciliation (sum, min, max), sample row-by-row diff, referential integrity checks, business reconciliation reports signed off by data owners, and parallel run when risk is high.

**Q64. How do you migrate PL/SQL and application code?**
- Automated conversion tools (AWS SCT, ora2pg, Ispirer, vendor tools) typically convert a large share and flag the rest. Manual effort concentrates on packages with state, dynamic SQL, `UTL_*` packages, autonomous transactions, collections, and exception semantics. Build unit tests per procedure first (characterisation tests on the source), then compare outputs after conversion.
- *Your differentiator:* using AI-assisted tools for code discovery, dependency mapping and explanation, with human review and tests as the control.

**Q65. Legacy application reverse engineering (for example PowerBuilder).**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S["Source code, DB objects,<br/>logs, screens"] --> X["Extract: call graph,<br/>SQL inventory, data lineage"]
    X --> AI["AI-assisted summarisation<br/>of modules and business rules"]
    AI --> V["SME validation"]
    V --> D["Documented functional model<br/>and target backlog"]
```

- Key point: AI speeds up understanding, but business rules must be validated with SMEs and tests.

**Q66. GDPR / data privacy archival programme: how do you design it?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Identify personal data<br/>discovery and classification"] --> B["Define retention rules<br/>by legal basis and purpose"]
    B --> C["Archive inactive data<br/>to cheaper, restricted storage"]
    C --> D["Access control, encryption,<br/>audit trail"]
    D --> E["Handle erasure requests<br/>and legal holds"]
    E --> F["Purge on expiry,<br/>evidence of deletion"]
```

- Design points: partition by date for fast archive and purge, referential integrity across archived data, searchable archive for legal requests, pseudonymisation, test restore of archived records, and alignment with India's DPDP Act as well as GDPR for global clients.

**Q67. Restructuring an OLAP system: how do you approach it?**
- Baseline pain (slow reports, wrong numbers, long loads), analyse usage and query patterns, redesign grain and conformed dimensions, introduce aggregates or semantic layer, optimise ETL (incremental loads, partitions), add data quality checks, validate with business users, and phase the cutover.

---

<a id="12-data-integration"></a>
## 12. Data Integration

**Q68. ETL vs ELT?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph ETL["ETL"]
        E1["Extract"] --> E2["Transform on separate engine"] --> E3["Load to warehouse"]
    end
    subgraph ELT["ELT"]
        L1["Extract"] --> L2["Load raw to lake or warehouse"] --> L3["Transform inside the platform<br/>(SQL, Spark, dbt)"]
    end
```

- ELT dominates in cloud: cheap storage, scalable compute, raw data preserved for reprocessing. ETL still fits when data must be filtered or masked before it lands.

**Q69. Batch vs streaming; Lambda vs Kappa?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph LAM["Lambda"]
        S1["Source"] --> B1["Batch layer"] --> SV1["Serving layer"]
        S1 --> SP1["Speed layer"] --> SV1
    end
    subgraph KAP["Kappa"]
        S2["Source"] --> ST["Single streaming pipeline<br/>replay from log for reprocessing"] --> SV2["Serving"]
    end
```

- Lambda: two code paths (more to maintain). Kappa: one streaming path. In practice, lakehouse engines (Spark Structured Streaming, Delta) unify batch and streaming.

**Q70. Change Data Capture methods?**

| Method | How | Trade-off |
|---|---|---|
| Log-based | Reads redo / WAL / binlog | Low impact, complete, needs privileges |
| Trigger-based | Triggers write to change table | Adds load to source |
| Timestamp / version column | Query by `updated_at` | Misses hard deletes |
| Snapshot diff | Compare full extracts | Heavy, simple |

**Q71. Kafka basics you should know.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    PR["Producers"] --> T["Topic with partitions<br/>ordered append-only log<br/>offsets"]
    T --> CG1["Consumer group A"]
    T --> CG2["Consumer group B"]
```

- Ordering is guaranteed **per partition**. Partition key decides placement. Consumer groups scale reads. Delivery semantics: at-most-once, at-least-once, exactly-once (idempotent producers plus transactions). Use a schema registry and the outbox pattern for database-to-event consistency.

**Q72. Handling bad data and failures in pipelines?**
- Idempotent loads (`MERGE` / upsert, overwrite partitions), checkpoints, dead-letter queues, quarantine tables, data quality gates, retries with backoff, alerting, backfill and replay procedures.

**Q73. REST and web services. (Honest answer for your profile.)**
- "I have hands-on experience with **XML-based web services (SOAP-style)** and Perl middleware, and I understand REST conceptually: resource-oriented URLs, HTTP verbs, stateless calls, JSON payloads, status codes, authentication with tokens (OAuth2, JWT), and idempotency. I can apply that quickly; the data-side concerns (pagination, rate limits, schema versioning, caching) are what I design around."
- Close the gap with a small project: build a read-only REST API over PostgreSQL with Python (FastAPI) and document it.

---

<a id="13-warehouse-lakehouse-spark-and-databricks"></a>
## 13. Warehouse, Lakehouse, Spark and Databricks

### 13.1 Evolution of Analytics Platforms

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    DW["Data warehouse<br/>structured, schema-on-write,<br/>BI-optimised"] --> DL["Data lake<br/>any data, cheap,<br/>schema-on-read, weak governance"]
    DL --> LH["Lakehouse<br/>lake storage plus ACID tables,<br/>governance, BI and ML on one copy"]
```

**Q74. Warehouse vs lake vs lakehouse?**

| | Warehouse | Lake | Lakehouse |
|---|---|---|---|
| Data | Structured | Any | Any |
| Storage | Proprietary or managed | Object store | Object store with table format (Delta, Iceberg, Hudi) |
| ACID | Yes | No | Yes |
| Workloads | BI, SQL | ML, raw storage | BI, ML, streaming |
| Governance | Strong | Weak | Strong (catalog, lineage) |

**Q75. Explain the medallion architecture.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRC["Sources"] --> BR["Bronze<br/>raw, append-only,<br/>full fidelity"] --> SL["Silver<br/>cleaned, deduplicated,<br/>conformed"] --> GD["Gold<br/>business-ready marts,<br/>aggregates, features"]
    GD --> BI["BI"]
    GD --> ML["ML and AI"]
```

**Q76. What does Delta Lake provide, and how does it work?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    T["Delta table"] --> PF["Parquet data files in object storage"]
    T --> TL["_delta_log<br/>JSON commits plus checkpoints<br/>(the transaction log)"]
    TL --> F1["ACID transactions"]
    TL --> F2["Time travel (VERSION AS OF)"]
    TL --> F3["Schema enforcement and evolution"]
    TL --> F4["MERGE, UPDATE, DELETE"]
```

- Maintenance: `OPTIMIZE` (compact small files, Z-ordering or liquid clustering), `VACUUM` (remove old files), manage retention. Table formats alternatives: Apache Iceberg, Hudi.

**Q77. Spark performance concepts?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    D["Driver builds plan"] --> EX["Executors process partitions in parallel"]
    EX --> SH["Shuffle: data moves between executors<br/>(expensive)"]
    SH --> OUT["Output"]
```

- Reduce shuffles, use **broadcast joins** for small tables, fix **data skew** (salting, adaptive query execution), right-size partitions (avoid many tiny files), cache only what is reused, prefer built-in functions to Python UDFs, use columnar formats (Parquet / Delta), push filters down.

**Q78. Databricks features a data engineer should explain.**
- Workspace and clusters (job vs all-purpose), Unity Catalog (governance: catalogs, schemas, tables, lineage, access control), Auto Loader (incremental file ingestion), Delta Live Tables / declarative pipelines, Workflows (orchestration), Databricks SQL warehouses, Structured Streaming, MLflow, cost control (job clusters, auto-termination, spot instances, Photon).

**Q79. Warehouse design on Redshift / Snowflake / BigQuery: what differs?**
- Redshift: provisioned or serverless, distribution and sort keys. Snowflake: separate storage and compute, virtual warehouses, micro-partitions, time travel and zero-copy clone. BigQuery: serverless, slot or on-demand pricing, partition and cluster tables. In all, avoid `SELECT *`, partition and cluster on filter columns, and watch scan-based costs.

**Q80. Semantic layer and BI performance?**
- Central metric definitions (semantic layer) prevent "three versions of revenue". Aggregates, extracts or caching, and well-modelled star schemas keep dashboards fast.

---

<a id="14-data-governance-quality-security-and-privacy"></a>
## 14. Data Governance, Quality, Security and Privacy

### 14.1 Governance Framework

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    GV["Data Governance"]
    GV --> OW["Ownership and stewardship<br/>roles, council, decision rights"]
    GV --> PL["Policies and standards<br/>classification, retention, sharing"]
    GV --> DQ["Data quality<br/>rules, monitoring, remediation"]
    GV --> MD["Metadata and catalog<br/>business glossary, lineage"]
    GV --> SE["Security and privacy<br/>access, masking, consent"]
    GV --> MM["Master and reference data"]
    GV --> LC["Lifecycle<br/>retention, archival, deletion"]
```

**Q81. How do you start a governance programme that people actually follow?**
- Start with a **business problem** (compliance, trusted reporting, AI readiness), not a framework. Appoint owners for a few critical data domains, define critical data elements, set measurable quality rules, publish a glossary and catalog, and embed controls in pipelines (data contracts, quality gates) so governance is automated rather than manual paperwork.

**Q82. Data quality dimensions and how you implement checks?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    DQ["Data quality"] --> D1["Accuracy"]
    DQ --> D2["Completeness"]
    DQ --> D3["Consistency"]
    DQ --> D4["Timeliness"]
    DQ --> D5["Uniqueness"]
    DQ --> D6["Validity"]
```

- Implement at ingestion and transformation: null and range checks, referential checks, duplicates, freshness, volume anomalies. Tools: Great Expectations, Deequ, dbt tests, Delta expectations, Databricks quality monitoring. Route failures to quarantine with alerts and owners.

**Q83. Data lineage and catalog: why do they matter?**
- Lineage supports impact analysis (what breaks if this column changes), audit, root cause analysis and regulatory proof. Catalog helps discovery and trust. Tools: Unity Catalog, Collibra, Alation, Purview, DataHub, OpenLineage.

**Q84. Security layers for data?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    L1["Network: private endpoints, firewalls"] --> L2["Identity: SSO, MFA, least privilege, RBAC / ABAC"]
    L2 --> L3["Data-level: row and column security, masking, tokenisation"]
    L3 --> L4["Encryption: at rest, in transit, key management"]
    L4 --> L5["Audit and monitoring: access logs, anomaly detection"]
```

**Q85. Explain masking, tokenisation, pseudonymisation and anonymisation.**
- Masking: obscure values (static for copies, dynamic at query time). Tokenisation: replace with a token mapped in a vault. Pseudonymisation: replace identifiers but re-identification possible with extra data (still personal data under GDPR). Anonymisation: irreversible (outside GDPR scope if truly anonymous).

**Q86. GDPR and the India DPDP Act: what must a data architect design for?**
- Data inventory and classification, lawful basis and consent tracking, purpose limitation, retention and deletion, right to access and erasure (including backups and archives), breach detection and notification, cross-border transfer controls, and privacy by design in the data model (separate identifiers from attributes).

**Q87. Master data management: when and how?**
- Needed when the same entity (customer, product, vendor) exists in many systems with conflicting values. Styles: registry, consolidation, coexistence, centralised. Core activities: match and merge, survivorship rules, golden record, stewardship workflow. Start with one domain.

---

<a id="15-modern-data-architecture-patterns"></a>
## 15. Modern Data Architecture Patterns

**Q88. Data mesh vs centralised platform?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph CEN["Centralised"]
        C1["Source systems"] --> C2["Central data team and platform"] --> C3["Consumers"]
    end
    subgraph MESH["Data mesh"]
        M1["Domain A<br/>owns data product"]
        M2["Domain B<br/>owns data product"]
        M3["Domain C<br/>owns data product"]
        M4["Self-serve platform<br/>plus federated governance"]
        M1 --- M4
        M2 --- M4
        M3 --- M4
    end
```

- Mesh principles: domain ownership, data as a product, self-serve platform, federated computational governance. It suits large organisations with mature domain teams. Risks: inconsistent standards, duplicated effort, skill gaps. A hybrid (central platform and standards, domain-owned products) is common.

**Q89. Data fabric vs data mesh?**
- Fabric is a technology-centric, metadata-driven integration layer (automation, active metadata). Mesh is an organisational and ownership model. They can complement each other.

**Q90. Event-driven architecture and CQRS?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    CMD["Commands (writes)"] --> WM[("Write model<br/>OLTP database")] --> EV["Event stream"]
    EV --> RM[("Read models<br/>search, cache, analytics store")]
    QRY["Queries (reads)"] --> RM
```

- CQRS separates write and read models so each is optimised. Combine with event sourcing for a full audit trail. Cost: eventual consistency and operational complexity.

**Q91. Reference architecture for a modern enterprise data platform.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRC["Sources<br/>ERP, CRM, apps, IoT, files"] --> ING["Ingest<br/>CDC, batch, streaming"]
    ING --> LAKE["Lakehouse storage<br/>bronze, silver, gold"]
    LAKE --> SERVE["Serve<br/>warehouse, SQL endpoints,<br/>APIs, feature store"]
    SERVE --> CON["Consume<br/>BI, apps, ML, GenAI"]
    GOV["Governance: catalog, lineage, quality, access"] --- LAKE
    OPS["Operations: orchestration, monitoring, CI/CD, FinOps"] --- LAKE
```

---

<a id="16-dataops-observability-and-finops"></a>
## 16. DataOps, Observability and FinOps

**Q92. What is DataOps?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    C["Code in Git<br/>SQL, pipelines, IaC"] --> B["CI: lint, unit tests,<br/>data tests"] --> D["CD: deploy to dev, test, prod<br/>environments"] --> M["Monitor<br/>quality, latency, cost"] --> F["Feedback and improvement"]
    F --> C
```

- Version control, automated tests, environment promotion, schema migration tools (Flyway, Liquibase), IaC (Terraform), orchestration (Airflow, Databricks Workflows), and data observability.

**Q93. Database observability: what do you monitor?**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    OB["Observability"]
    OB --> HM["Health: availability, replication lag,<br/>backup status, disk, connections"]
    OB --> PM["Performance: top SQL, waits,<br/>latency percentiles, locks"]
    OB --> CP["Capacity: growth, IOPS, memory"]
    OB --> SC["Security: failed logins, privilege changes"]
    OB --> DQ["Data: freshness, volume, schema drift"]
```

- Tools: CloudWatch, Datadog (you have exposure), Prometheus and Grafana, Oracle Enterprise Manager, pgwatch, Performance Insights. Define SLOs (for example 99.9 percent of queries under 200 ms), alert on symptoms, not only causes.

**Q94. FinOps for data platforms?**
- Visibility (tags, cost per team and pipeline), optimisation (right-size, auto-terminate, spot, storage tiers, query tuning, partition pruning), governance (budgets, quotas, approvals), and unit economics (cost per TB processed, per report, per customer).

**Q95. Infrastructure as Code for databases?**
- Terraform or CloudFormation for instances, parameter groups, subnets, IAM and backups, plus schema migrations in CI/CD. Benefits: repeatable environments, audit, drift detection, disaster recovery rebuild.

---

<a id="17-ai-and-data"></a>
## 17. AI and Data

**Q96. What makes data "AI-ready"?**
- Quality, lineage, governance and access control, consistent semantics, enough history, labelled or well-described data, privacy controls, and pipelines that deliver fresh data reliably. Most AI project failures trace back to data, not models.

**Q97. Explain RAG and the role of a vector database.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    DOC["Documents and data"] --> CH["Chunk and clean"] --> EM["Create embeddings"] --> VS[("Vector store<br/>pgvector, OpenSearch, Atlas")]
    Q["User question"] --> QE["Embed the question"] --> VS
    VS --> TOP["Top-k relevant chunks"] --> LLM["LLM with context"] --> ANS["Grounded answer<br/>with citations"]
```

- Choosing a vector store: if you already run PostgreSQL, **pgvector** is often enough at moderate scale. Dedicated engines or OpenSearch for large scale, hybrid (keyword plus vector) search, and advanced filtering. Concerns: access control on retrieved data, freshness of embeddings, evaluation of answer quality, cost.

**Q98. How do you use AI tools in database engineering responsibly?**
- Good uses: code explanation and discovery, documentation, boilerplate scripts, test data, SQL conversion drafts, review checklists. Controls: no sensitive data in prompts without approved enterprise tooling, human review, tests as the gate, reproducible prompts, and tracking productivity and quality. (This matches your experience with Copilot, Windsurf and enterprise Claude.)

**Q99. Feature store and ML data pipelines?**
- A feature store centralises computed features for training and serving consistency (offline and online stores), prevents training-serving skew, and enables reuse. Needs lineage, versioning and point-in-time correctness to avoid leakage.

---

<a id="18-data-practice-leadership"></a>
## 18. Data Practice Leadership

### 18.1 Data Practice Operating Model

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    STR["Strategy: market focus, partners,<br/>target industries, offerings"]
    STR --> OFF["Offerings<br/>assessment, migration factory,<br/>modernisation, platform engineering,<br/>governance, AI-ready data, managed services"]
    STR --> IP["Accelerators and IP<br/>conversion tools, test harnesses,<br/>reference architectures, templates"]
    STR --> TAL["Talent<br/>skill matrix, certifications,<br/>bench and hiring plan, mentoring"]
    STR --> PRE["Pre-sales<br/>RFP response, solutioning,<br/>estimation, proofs of concept"]
    STR --> DEL["Delivery excellence<br/>quality gates, reviews,<br/>risk management"]
    STR --> PAR["Partnerships<br/>cloud and platform vendors"]
    OFF --> MET["Metrics: revenue, margin, win rate,<br/>utilisation, reuse, NPS, attrition"]
    IP --> MET
    TAL --> MET
    PRE --> MET
    DEL --> MET
    PAR --> MET
```

**Q100. How would you build or grow a data practice?**
- Start from market demand and client pain: modernisation (legacy to cloud), analytics platforms, governance and compliance, AI-ready data. Define 4 to 6 **offerings** with clear outcomes. Build **accelerators** (assessment questionnaires, code conversion toolkits, validation frameworks) to improve margin and differentiate. Create a **talent pipeline** (skill matrix, certification paths, shadowing). Build **partner** relationships, publish reference architectures and case studies, and measure with a balanced scorecard.

**Q101. How do you respond to an RFP? (You worked on RFP activity.)**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    R1["Qualify: bid or no-bid"] --> R2["Understand requirements<br/>and hidden concerns"]
    R2 --> R3["Solution: architecture,<br/>approach, tools, team"]
    R3 --> R4["Estimate: effort, schedule,<br/>assumptions, risks"]
    R4 --> R5["Commercials: pricing model,<br/>margin, contract terms"]
    R5 --> R6["Differentiators: accelerators,<br/>case studies, win themes"]
    R6 --> R7["Review: red team,<br/>leadership sign-off"]
    R7 --> R8["Presentation and negotiation"]
```

- State assumptions explicitly, price risk (data quality, unknown code volume), propose a **pilot or assessment phase** before fixed-price commitments, and show a transition plan.

**Q102. Pricing models: T&M, fixed price, outcome-based, managed services?**
- T&M for uncertain scope. Fixed price when scope is well defined after assessment. Outcome-based or unit-based (per object migrated, per TB) when you have mature accelerators and benchmarks. Managed services (run) with SLAs and continuous improvement. Protect margin with change control, assumptions and buffers.

**Q103. How do you ensure delivery quality across multiple projects?**
- Standard methodology and templates, architecture review board, code and design reviews, automated test and validation frameworks, definition of done, risk and issue cadence, stage gates (assessment, design, UAT, cutover readiness), and lessons-learned fed back into the accelerators.

**Q104. How do you build and retain a team?**
- Clear career paths and skill matrix, certifications tied to project needs, pairing seniors and juniors, rotation between build and run, recognition for reusable assets, and honest feedback. Retention follows meaningful work and growth.

**Q105. How do you handle a client escalation?**
- Acknowledge and listen, separate facts from perceptions, stabilise first (workaround, war-room), find root cause with data, communicate a recovery plan with dates, follow up, and run a retrospective with preventive actions. Keep the client informed even when there is no news.

**Q106. How do you measure the health of a practice?**

| Dimension | Metrics |
|---|---|
| Growth | Revenue, pipeline, win rate, new logos |
| Profitability | Gross margin, pricing realisation, utilisation |
| Delivery | On-time and on-budget, defect leakage, SLA compliance |
| Customer | NPS, references, repeat business |
| People | Attrition, certification coverage, bench ageing |
| Innovation | Accelerator reuse, patents or assets, thought leadership |

**Q107. If you join a GCC or product company instead of a services firm, what changes in your practice mindset?**
- You move from selling projects to **owning a platform as a product**: internal customers, roadmap, SLAs and SLOs, cost to serve (chargeback), reliability and security by design, adoption metrics, and long-term technical debt management. Your services strengths (assessment, migration, standardisation, vendor management) transfer directly to building a **data CoE or platform engineering** function.

---

<a id="19-scenario-and-case-study-questions"></a>
## 19. Scenario and Case-Study Questions

### Case 1: Modernise a Legacy Oracle Estate (500 databases)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    A["Inventory 500 databases<br/>size, version, features, dependencies,<br/>licence usage"] --> B["Classify by business criticality<br/>and technical complexity"]
    B --> C{"Strategy per group"}
    C -->|"Simple and standard"| D["Replatform to managed Oracle<br/>or retire and consolidate"]
    C -->|"Licence-heavy, few Oracle-specific features"| E["Refactor to PostgreSQL"]
    C -->|"Analytical"| F["Move to lakehouse or warehouse"]
    C -->|"Complex, RAC or special features"| G["Retain or move to Exadata cloud service"]
    D --> H["Waves with migration factory,<br/>automation, testing, cutover runbooks"]
    E --> H
    F --> H
    G --> H
    H --> I["Hypercare, optimise, decommission<br/>and track savings"]
```

- Talk about factory approach: standardised assessment, tooling, reusable test harness, wave planning, risk-based sequencing, governance, and savings tracking.

### Case 2: Design a Data Platform for a Retail Company

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    POS["POS, e-commerce, ERP, CRM"] --> CDC["CDC and API ingestion"] --> BZ["Bronze (raw)"]
    BZ --> SZ["Silver (clean, conformed)"] --> GZ["Gold marts:<br/>sales, inventory, customer 360"]
    GZ --> BI["BI dashboards"]
    GZ --> ML["Demand forecast, recommendations"]
    STR["Streaming: clickstream, stock events"] --> BZ
    GOV["Catalog, quality, masking of customer data"] --- SZ
```

- Cover: latency tiers (real-time stock vs daily finance), PII handling, cost control, data contracts with source teams, and a phased roadmap with quick wins.

### Case 3: A Critical Report Takes 4 Hours; The Business Wants 15 Minutes

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    A["Profile the report query and ETL"] --> B{"Where is time spent?"}
    B -->|"Large scans"| C["Partition, columnar format,<br/>pre-aggregate"]
    B -->|"Bad joins or stats"| D["Fix stats, indexes, rewrite SQL"]
    B -->|"Row-by-row ETL"| E["Set-based or Spark rewrite,<br/>incremental loads"]
    B -->|"Resource contention"| F["Workload isolation, scheduling,<br/>separate compute"]
    C --> G["Validate result equality and measure"]
    D --> G
    E --> G
    F --> G
```

### Case 4: Zero-Downtime Migration of a 24x7 Core Database

- Approach: full load plus CDC, parallel validation, read traffic shift first (read replicas on target), write cutover in a short freeze window, rollback by reverse replication, rehearse at least twice, communicate with stakeholders, and keep the source read-only for a defined period.

### Case 5: Data Breach Suspected on a Reporting Database

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    I1["Contain: revoke credentials,<br/>isolate network"] --> I2["Preserve evidence: logs, snapshots"]
    I2 --> I3["Investigate: audit logs, access patterns,<br/>scope of data"]
    I3 --> I4["Notify: security, legal, regulators<br/>within required timelines"]
    I4 --> I5["Remediate and harden:<br/>least privilege, masking, monitoring"]
    I5 --> I6["Post-incident review"]
```

### Case 6: Choose a Database for a Global Gaming Leaderboard and Player Profile System
- Leaderboard: Redis sorted sets (low latency). Player profile: DynamoDB or MongoDB (key-based, flexible). Purchases: relational for ACID. Analytics: stream to lakehouse. Multi-region: global tables or active-active with conflict strategy.

---

<a id="20-behavioural-questions-and-your-story-bank"></a>
## 20. Behavioural Questions and Your Story Bank

### 20.1 STAR Structure

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S["Situation<br/>context, scale, stakes"] --> T["Task<br/>your responsibility"] --> A["Action<br/>what you did and why<br/>(decisions, trade-offs)"] --> R["Result<br/>numbers, lessons, follow-ups"]
```

### 20.2 Story Bank Mapped to Your Experience

| Story | Use it for questions about | Key points to prepare |
|---|---|---|
| SQL Server to Oracle migration (on-premises) | Delivery, technical depth, risk | Assessment, conversion issues, test strategy, cutover, rollback |
| SQL Server to Oracle migration (cloud) | Cloud skills, change management | What differed from on-premises: networking, security, licensing, monitoring |
| Enterprise GDPR archival | Compliance, design, stakeholder management | Data discovery, retention rules, archival design, evidence of deletion |
| Restructuring an enterprise OLAP system | Architecture, performance, business impact | Pain points, redesign, measurable improvement |
| MongoDB performance tuning and replication | Troubleshooting, NoSQL depth | Diagnosis steps, indexes, replica set behaviour, outcome |
| PL/SQL development and debugging | Engineering craft, code quality | Bulk processing, profiling, debugging a hard defect |
| Perl and XML web services middleware | Integration, legacy modernisation | Design, challenges, how you would modernise it today |
| PowerBuilder reverse engineering with AI tools | Innovation, productivity, risk control | Workflow, validation with SMEs, productivity gain |
| RFP response | Pre-sales, communication, commercial thinking | Your role, solution, estimate, lessons |
| OCI Migration Architect and Databricks certifications | Learning agility | What you learnt and applied |

### 20.3 Common Behavioural Questions with Guidance

**Q108. Why are you leaving a services company after so many years?**
- Frame positively: "I have delivered across many client environments and I enjoy it. I now want to own a platform and its outcomes for the long term: deeper architecture decisions, product roadmap, and seeing systems evolve over years rather than project to project."
- Avoid criticising the previous employer. Keep compensation out of the opening answer; discuss it only when the interviewer raises it.

**Q109. Why this company / GCC?**
- Research the business, data landscape and mandate. Connect your experience (migrations, platform, governance) to their needs, and mention scale, domain and ownership.

**Q110. Where do you see yourself in five years?**
- "Leading data architecture or a data platform / CoE, mentoring architects, and driving AI-ready data foundations."

**Q111. Tell me about a failure.**
- Choose a real one with learning: for example, an underestimated migration effort or a cutover issue. Show ownership, the corrective mechanism you introduced (pilot-based estimation, rehearsals, validation automation).

**Q112. Tell me about a conflict with a stakeholder or client.**
- Describe the difference in goals, how you gathered facts, proposed options with trade-offs, and reached an agreement. Highlight what you learned about communication.

**Q113. How do you stay current at this stage of your career?**
- Certifications (OCI, Databricks), hands-on labs, reading engineering blogs, trying AI-assisted tools on real work, and mentoring juniors (teaching reinforces learning).

**Q114. Are you more of a hands-on engineer or a manager?**
- "A hands-on architect and leader. I can read code and plans, find bottlenecks and prototype, and I also build teams and run delivery. I stay close enough to the technology to make credible decisions."

**Q115. Would you consider independent consulting instead of a full-time role?**
- If asked, answer honestly and briefly: "I am open to both. My priority is meaningful ownership and architecture work, and a full-time role with long-term responsibility is my preferred path."

**Q116. What is your biggest weakness?**
- Pick something real and managed: for example, limited hands-on exposure to REST API development, and how you are closing it (a small project, courses). Shows self-awareness.

**Q117. Are you comfortable reporting to or working with someone younger?**
- Yes: judge people by capability and clarity of goals. You value fresh perspective and bring experience as support.

---

<a id="21-questions-to-ask-the-interviewer"></a>
## 21. Questions to Ask the Interviewer

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    Q["Questions to ask"]
    Q --> Q1["Role<br/>What does success look like in 6 and 12 months?<br/>Hands-on vs leadership split?"]
    Q --> Q2["Technology<br/>Current data stack and biggest technical debt?<br/>Cloud and platform strategy?"]
    Q --> Q3["Team<br/>Team size and skills?<br/>How are architecture decisions made?"]
    Q --> Q4["Business<br/>Key data products and users?<br/>Where is data blocking the business?"]
    Q --> Q5["Growth<br/>Learning budget and certification support?<br/>Career path for architects?"]
```

---

<a id="22-last-minute-revision-sheet"></a>
## 22. Last-Minute Revision Sheet

### 22.1 One-Line Definitions

| Term | One line |
|---|---|
| ACID | Atomic, consistent, isolated, durable transactions |
| MVCC | Versioned rows so readers and writers do not block each other |
| CAP | Under partition, choose consistency or availability |
| RPO / RTO | Acceptable data loss / acceptable downtime |
| CDC | Capturing changes from logs for incremental movement |
| SCD Type 2 | New row per change with validity dates |
| Medallion | Bronze raw, Silver clean, Gold business-ready |
| Data mesh | Domain-owned data products with federated governance |
| Delta Lake | ACID tables on object storage via a transaction log |
| RAG | Retrieve relevant data, then generate grounded answers |
| Pseudonymisation | Replace identifiers but re-identification still possible |

### 22.2 Pick-the-Tool Cheat Sheet

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    N1["Slow SQL"] --> T1["Execution plan, AWR/ASH,<br/>pg_stat_statements, SQL Monitor"]
    N2["Migration"] --> T2["SCT / ora2pg, DMS / GoldenGate,<br/>validation scripts"]
    N3["Streaming"] --> T3["Kafka / Kinesis,<br/>Spark Structured Streaming"]
    N4["Quality"] --> T4["Great Expectations, dbt tests,<br/>Delta expectations"]
    N5["Governance"] --> T5["Unity Catalog, Purview,<br/>Collibra, DataHub"]
    N6["IaC"] --> T6["Terraform, CloudFormation,<br/>Flyway / Liquibase"]
```

### 22.3 Ten Numbers and Facts to Remember

1. Optimizer decisions depend on **statistics**; stale statistics are the first suspect.
2. Commit durability comes from **redo / WAL**, not data-block writes.
3. Odd number of voters avoids split-brain in elections.
4. DR tiers: backup-restore, pilot light, warm standby, active-active.
5. Normalise first, denormalise with evidence.
6. Declare the **grain** before designing a fact table.
7. Delta Lake: `OPTIMIZE` for small files, `VACUUM` for old files.
8. Spark: shuffles and skew are the usual slowdowns.
9. 3-2-1 backup rule and **tested restores**.
10. AI helps discovery and drafting; tests and SMEs are the control.

### 22.4 Seven-Day Preparation Plan

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    D1["Day 1<br/>Positioning, intro,<br/>story bank"] --> D2["Day 2<br/>Modelling and SQL tuning"]
    D2 --> D3["Day 3<br/>Oracle and PostgreSQL internals,<br/>HA and DR"]
    D3 --> D4["Day 4<br/>Migration and cloud databases"]
    D4 --> D5["Day 5<br/>Lakehouse, Spark, governance"]
    D5 --> D6["Day 6<br/>Practice leadership and case studies"]
    D6 --> D7["Day 7<br/>Mock interview aloud,<br/>refine answers"]
```

---

### Suggested Follow-Ups

Ask for deeper files on: **Oracle internals and AWR reading**, **Oracle to PostgreSQL migration playbook**, **data modelling exercises with worked examples**, **Spark and Databricks interview Q&A**, **data governance operating model**, **mock interview scripts for a data practice head role**, or **a one-page resume and LinkedIn summary aligned to these answers**.

*Notes: Tool names, features and regulations evolve. Verify current product details and legal requirements (GDPR, India's DPDP Act and its rules) before quoting them in an interview or a client document.*
