# Cloud Databases — What to Know for the Job (AWS First)

A learning guide with plain grayscale, solid-line diagrams (Mermaid `neutral` theme; no colors, no dashed or dotted lines), followed by a **hands-on practical primer** you can do online.

> **Viewing tip:** Diagrams render in GitHub, GitLab, Obsidian, VS Code (with a Mermaid Markdown preview extension) and most Markdown tools.

---

## Contents

1. [Executive Summary](#0-executive-summary)
2. [The Map of Cloud Database Types](#1-the-map-of-cloud-database-types)
3. [Core Concepts You Must Know (all clouds)](#2-core-concepts-you-must-know)
4. [AWS Databases in Depth](#3-aws-databases-in-depth)
5. [Azure Databases (overview)](#4-azure-databases-overview)
6. [Google Cloud Databases (overview)](#5-google-cloud-databases-overview)
7. [Oracle Cloud, Databricks, Snowflake, MongoDB Atlas](#6-other-important-platforms)
8. [Cross-Cloud Equivalence Table](#7-cross-cloud-equivalence-table)
9. [What to Know to Get the Job](#8-what-to-know-to-get-the-job)
10. [Learning Roadmap](#9-learning-roadmap)
11. [Practical Primer: Practise Online](#10-practical-primer)
12. [Hands-on Labs (with commands)](#11-hands-on-labs)
13. [Interview Question Bank](#12-interview-question-bank)

---

## 0. Executive Summary

- Cloud databases fall into **7 families**: relational (OLTP), key-value, document, wide-column, graph, in-memory cache, and analytical (warehouse / lakehouse). Newer additions: time-series, search, and vector.
- **Must-know for most senior roles:** a managed relational database (RDS / Aurora PostgreSQL and Oracle), one NoSQL (DynamoDB or MongoDB-compatible), one analytics platform (Redshift or Databricks / Snowflake), plus **migration (DMS + SCT)**, **HA/DR**, **security**, **performance tuning** and **cost control**.
- **AWS first:** RDS, Aurora, DynamoDB, ElastiCache, DocumentDB, Redshift, Neptune, Keyspaces, OpenSearch, DMS, plus S3, Glue and Athena for the lake.
- Skills that already carry over well: Oracle PL/SQL (RDS for Oracle), PostgreSQL (RDS / Aurora PostgreSQL), MongoDB (Atlas / DocumentDB), Databricks (on AWS), migration architecture (DMS / SCT).
- The practical primer shows how to practise **free or near-free**: local Docker, free tiers, and budget guards.

---

## 1. The Map of Cloud Database Types

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    ROOT["Cloud Databases"]
    ROOT --> REL["Relational (SQL, OLTP)"]
    ROOT --> NOS["NoSQL"]
    ROOT --> ANA["Analytical (OLAP)"]
    ROOT --> SPE["Specialised"]
    REL --> R1["Managed engines<br/>Oracle, PostgreSQL, MySQL, SQL Server"]
    REL --> R2["Cloud-native relational<br/>Aurora, AlloyDB, Spanner, Autonomous DB"]
    NOS --> N1["Key-value<br/>DynamoDB"]
    NOS --> N2["Document<br/>MongoDB, DocumentDB, Cosmos DB"]
    NOS --> N3["Wide-column<br/>Cassandra, Keyspaces, Bigtable"]
    NOS --> N4["Graph<br/>Neptune"]
    ANA --> A1["Data warehouse<br/>Redshift, BigQuery, Synapse, Snowflake"]
    ANA --> A2["Lakehouse<br/>Databricks, Delta Lake, Athena on S3"]
    SPE --> S1["In-memory cache<br/>Redis / Valkey, Memcached"]
    SPE --> S2["Time-series<br/>InfluxDB, Timestream"]
    SPE --> S3["Search<br/>OpenSearch, Elasticsearch"]
    SPE --> S4["Vector<br/>pgvector, OpenSearch vector"]
```

### 1.1 Family at a Glance

| Family | Data shape | Strength | Typical use | Example services |
|---|---|---|---|---|
| Relational | Tables, rows, joins | ACID transactions, SQL, constraints | ERP, banking, order systems | RDS, Aurora, Azure SQL, Cloud SQL |
| Key-value | Key to value | Massive scale, single-digit ms | Sessions, carts, IoT state | DynamoDB |
| Document | JSON documents | Flexible schema | Catalogues, profiles, CMS | MongoDB, DocumentDB, Cosmos DB |
| Wide-column | Rows with dynamic columns | Write-heavy, huge scale | Telemetry, messaging | Cassandra, Keyspaces, Bigtable |
| Graph | Nodes and edges | Relationship queries | Fraud, recommendations | Neptune |
| In-memory | Key-value in RAM | Microsecond latency | Caching, leaderboards | ElastiCache, MemoryDB |
| Warehouse | Columnar tables | Fast analytics over huge data | BI, reporting | Redshift, BigQuery, Snowflake |
| Lakehouse | Files (Parquet / Delta) plus SQL engine | Cheap storage, ML plus BI | Data engineering, AI | Databricks, Athena |
| Time-series | Timestamped points | Ingest and downsample | Monitoring, IoT | Timestream, InfluxDB |
| Search | Inverted index | Full-text and log search | Site search, logs | OpenSearch |
| Vector | Embeddings | Similarity search | GenAI, RAG | pgvector, OpenSearch |

### 1.2 "Which Database Should I Use?" Decision Flow

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    START["New workload"] --> Q1{"Need multi-row ACID<br/>transactions and joins?"}
    Q1 -->|"Yes"| Q2{"Legacy Oracle or SQL Server<br/>features required?"}
    Q2 -->|"Yes"| ORA["RDS for Oracle or RDS for SQL Server"]
    Q2 -->|"No"| Q3{"Need very high throughput<br/>or fast failover?"}
    Q3 -->|"Yes"| AUR["Aurora PostgreSQL or MySQL"]
    Q3 -->|"No"| RDSP["RDS PostgreSQL or MySQL"]
    Q1 -->|"No"| Q4{"Access pattern is<br/>known and key-based?"}
    Q4 -->|"Yes, extreme scale"| DDB["DynamoDB"]
    Q4 -->|"Flexible JSON documents"| DOC["DocumentDB or MongoDB Atlas"]
    Q4 -->|"Relationships are the query"| GRP["Neptune"]
    Q4 -->|"Analytics over large data"| Q5{"Warehouse or lake?"}
    Q5 -->|"SQL warehouse"| RS["Redshift"]
    Q5 -->|"Lake plus ML"| DBX["S3 plus Databricks or Athena"]
    Q4 -->|"Sub-millisecond reads"| CACHE["ElastiCache"]
```

---

<a id="2-core-concepts-you-must-know"></a>
## 2. Core Concepts You Must Know

These show up in **every** cloud database interview.

### 2.1 OLTP vs OLAP

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph OLTP["OLTP (operational)"]
        O1["Many small transactions"]
        O2["Row-oriented storage"]
        O3["Normalised schema"]
        O4["RDS, Aurora, DynamoDB"]
    end
    subgraph OLAP["OLAP (analytical)"]
        A1["Few large scans and aggregates"]
        A2["Column-oriented storage"]
        A3["Star or snowflake schema"]
        A4["Redshift, BigQuery, Snowflake, Databricks"]
    end
    OLTP -->|"ETL / ELT / CDC"| OLAP
```

### 2.2 ACID vs BASE

| ACID (relational) | BASE (many NoSQL) |
|---|---|
| Atomicity: all or nothing | Basically Available |
| Consistency: valid state to valid state | Soft state |
| Isolation: concurrent transactions do not interfere | Eventual consistency |
| Durability: committed data survives crashes | Favours availability and scale |

### 2.3 CAP Theorem

During a network **Partition** you must choose **Consistency** or **Availability**.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    CAP["CAP Theorem<br/>pick two (partition tolerance is mandatory in distributed systems)"]
    CAP --> CP["CP systems<br/>consistent, may refuse requests<br/>MongoDB primary, HBase, strongly consistent DynamoDB reads"]
    CAP --> AP["AP systems<br/>always answer, may be stale<br/>Cassandra / Keyspaces, DynamoDB eventually consistent reads"]
    CAP --> CA["CA (single node only)<br/>traditional single-instance RDBMS"]
```

### 2.4 High Availability vs Disaster Recovery

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    HA["High Availability<br/>survive component or AZ failure<br/>automatic, seconds to minutes<br/>Multi-AZ, replicas"]
    DR["Disaster Recovery<br/>survive Region failure<br/>cross-Region replica, backups, Global Database"]
    HA --> RTO["RTO: how long you can be down"]
    DR --> RTO
    HA --> RPO["RPO: how much data you can lose"]
    DR --> RPO
```

| Strategy | RPO | RTO | Cost |
|---|---|---|---|
| Backup and restore | Hours | Hours | Lowest |
| Pilot light | Minutes | Tens of minutes | Low |
| Warm standby | Seconds to minutes | Minutes | Medium |
| Multi-site active-active | Near zero | Near zero | Highest |

### 2.5 Replication, Sharding and Partitioning

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph REP["Replication: copies of the SAME data"]
        P1[("Primary")] -->|"sync (Multi-AZ standby)"| S1[("Standby")]
        P1 -->|"async (read replica)"| R1[("Read replica")]
    end
    subgraph SHD["Sharding: SPLIT data across nodes"]
        RT["Router / partition key hash"] --> SH1[("Shard 1<br/>keys A-H")]
        RT --> SH2[("Shard 2<br/>keys I-P")]
        RT --> SH3[("Shard 3<br/>keys Q-Z")]
    end
```

### 2.6 Other Essentials Checklist

- **Indexing:** B-tree, composite, covering, partial; bitmap (Oracle); GIN / GiST (PostgreSQL); GSI / LSI (DynamoDB).
- **Isolation levels:** read committed, repeatable read, serializable; MVCC in PostgreSQL and Oracle.
- **Normalisation vs denormalisation:** relational normalises, NoSQL denormalises for access patterns.
- **Consistency models:** strong, eventual, read-your-writes.
- **Connection pooling:** RDS Proxy, PgBouncer (databases have limited connections).
- **Backup types:** automated (point-in-time recovery), snapshots, logical dumps.
- **Encryption:** at rest (KMS), in transit (TLS), column-level.
- **Observability:** metrics, slow query logs, wait events, execution plans.

---

<a id="3-aws-databases-in-depth"></a>
## 3. AWS Databases in Depth

### 3.1 AWS Database Landscape

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    AWS["AWS Database Services"]
    AWS --> REL["Relational"]
    AWS --> NOSQL["NoSQL"]
    AWS --> MEM["In-memory"]
    AWS --> ANL["Analytics"]
    AWS --> MIG["Migration"]
    REL --> RDS["Amazon RDS<br/>Oracle, SQL Server, PostgreSQL,<br/>MySQL, MariaDB, Db2"]
    REL --> AUR["Amazon Aurora<br/>PostgreSQL and MySQL compatible"]
    REL --> DSQL["Aurora DSQL<br/>distributed SQL"]
    NOSQL --> DDB["DynamoDB<br/>key-value and document"]
    NOSQL --> DOC["DocumentDB<br/>MongoDB-compatible"]
    NOSQL --> KEY["Keyspaces<br/>Cassandra-compatible"]
    NOSQL --> NEP["Neptune<br/>graph"]
    NOSQL --> TS["Timestream<br/>time-series"]
    MEM --> EC["ElastiCache<br/>Redis OSS / Valkey, Memcached"]
    MEM --> MDB["MemoryDB<br/>durable Redis-compatible"]
    ANL --> RS["Redshift<br/>warehouse"]
    ANL --> ATH["Athena<br/>SQL on S3"]
    ANL --> OS["OpenSearch Service<br/>search and logs"]
    ANL --> GLU["Glue<br/>ETL and catalog"]
    MIG --> DMS["DMS<br/>Database Migration Service"]
    MIG --> SCT["SCT<br/>Schema Conversion Tool"]
```

> Availability of some services changes over time (for example, parts of Timestream and QLDB). Always check the AWS "database" page before building a plan around a niche service.

### 3.2 Amazon RDS — Managed Relational Databases

RDS runs a standard engine for you: AWS handles hardware, OS patching, backups, failover and monitoring. **You still handle** schema, queries, indexing, parameters, users and cost.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    APP["Application"] --> EP["DB endpoint (DNS name)"]
    subgraph VPC["VPC"]
        subgraph AZA["AZ a (private DB subnet)"]
            PRI[("Primary DB instance<br/>EBS storage")]
        end
        subgraph AZB["AZ b (private DB subnet)"]
            STB[("Multi-AZ standby<br/>synchronous copy")]
        end
        SG["Security group<br/>allow DB port from app SG only"]
    end
    EP --> PRI
    PRI -->|"synchronous replication"| STB
    PRI -->|"automated backups and transaction logs"| S3[("S3 (managed by AWS)")]
    PRI -->|"asynchronous replication"| RR[("Read replica<br/>same or other Region")]
```

**Key concepts**

| Concept | Meaning |
|---|---|
| DB instance class | Compute and memory size (for example `db.r6g.large`, `db.t4g.micro`) |
| Storage types | gp3, io1 / io2 (Provisioned IOPS), magnetic (legacy). Storage autoscaling available |
| Multi-AZ | Synchronous standby in another AZ for **HA**. Failover by DNS change, usually 60 to 120 seconds |
| Read replica | Asynchronous copy for **read scaling** or cross-Region DR. Can be promoted |
| Automated backups | Daily snapshot plus transaction logs, **point-in-time restore** (retention 0 to 35 days) |
| Manual snapshots | Kept until you delete them, shareable across accounts |
| Parameter group | Engine configuration settings |
| Option group | Extra engine features (Oracle options such as Oracle Data Pump, APEX, etc.) |
| Subnet group | Subnets (across AZs) where RDS may place instances |
| RDS Proxy | Connection pooling, fast failover |
| Maintenance window | When AWS applies patches |
| Performance Insights | Database load and top SQL visualisation |
| Enhanced Monitoring | OS-level metrics |
| IAM database authentication | Token-based login instead of password |

**Multi-AZ options:** Multi-AZ instance (one standby, not readable), Multi-AZ DB cluster (two readable standbys, for MySQL and PostgreSQL).

#### RDS for Oracle (relevant to your PL/SQL background)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    LIC{"Licensing model"}
    LIC -->|"License Included"| LI["Pay hourly, Standard Edition Two<br/>(edition availability varies)"]
    LIC -->|"Bring Your Own License"| BYOL["Use your existing Oracle licences"]
    EDIT["Deployment type"]
    EDIT --> STD["RDS for Oracle<br/>managed, limited OS access"]
    EDIT --> CUS["RDS Custom for Oracle<br/>you get OS and DB access<br/>for legacy or packaged apps"]
    EDIT --> EC2["Oracle on EC2<br/>full control, full responsibility"]
```

| Topic | RDS for Oracle | Oracle on EC2 |
|---|---|---|
| OS / SYSDBA access | Restricted (master user, RDS procedures) | Full |
| Patching and backups | Automated by AWS | You (RMAN, Data Guard) |
| RAC | Not supported | Not natively on EC2 without workarounds |
| Data movement | Data Pump via DB link or S3 integration, DMS, GoldenGate | Anything |
| Best for | Standard OLTP, lower ops effort | Special features and total control |

### 3.3 Amazon Aurora — Cloud-Native Relational

Aurora is a MySQL- and PostgreSQL-compatible engine with a **distributed, shared storage layer**. Compute (writer and readers) is separated from storage.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    APP["Application"] --> WEP["Cluster (writer) endpoint"]
    APP --> REP["Reader endpoint (load-balanced)"]
    WEP --> W["Writer instance"]
    REP --> R1["Reader 1"]
    REP --> R2["Reader 2"]
    subgraph VOL["Cluster volume: shared, auto-growing (up to 128 TiB)"]
        subgraph AZA["AZ a"]
            C1[("Copy 1")]
            C2[("Copy 2")]
        end
        subgraph AZB["AZ b"]
            C3[("Copy 3")]
            C4[("Copy 4")]
        end
        subgraph AZC["AZ c"]
            C5[("Copy 5")]
            C6[("Copy 6")]
        end
    end
    W --- VOL
    R1 --- VOL
    R2 --- VOL
```

- **6 copies of data across 3 AZs**; tolerates loss of an AZ plus one more copy for reads.
- Up to **15 readers** share the same storage, so replica lag is typically milliseconds.
- **Failover** in about 30 seconds or less (a reader is promoted).
- **Aurora Serverless v2:** compute scales in fine-grained units (ACUs), good for variable workloads.
- **Aurora Global Database:** one primary Region plus read-only Regions, storage-level replication (usually under a second lag) for DR and global reads.
- **Backtrack (MySQL), cloning, parallel query, I/O-Optimized pricing** are well-known features.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph R1["Primary Region (ap-south-1)"]
        W["Writer"] --- RD["Readers"]
        V1[("Cluster volume")]
    end
    subgraph R2["Secondary Region (ap-southeast-1)"]
        SR["Read-only readers"]
        V2[("Replicated volume")]
    end
    V1 -->|"storage-level replication, typically under 1 second"| V2
    R2 -->|"promote on regional failure"| W
```

**RDS vs Aurora in one view**

| | RDS (PostgreSQL / MySQL) | Aurora |
|---|---|---|
| Storage | EBS volume per instance | Shared distributed cluster volume |
| Replicas | Up to 15 (MySQL / PostgreSQL), async | Up to 15, low lag |
| Failover | About 60 to 120 s (Multi-AZ) | Often about 30 s or less |
| Cost | Lower for small and steady loads | Higher base, better at scale |
| Oracle / SQL Server | Yes | No |

### 3.4 Amazon DynamoDB — Key-Value / Document at Any Scale

Fully managed, serverless, single-digit-millisecond NoSQL. You design around **access patterns**, not joins.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    T["Table: Orders"]
    T --> PK["Partition key (HASH)<br/>CustomerId"]
    T --> SK["Sort key (RANGE, optional)<br/>OrderDate"]
    T --> IT["Items (rows)<br/>flexible attributes, up to 400 KB"]
    T --> GSI["Global Secondary Index<br/>different partition and sort key,<br/>own capacity, eventually consistent"]
    T --> LSI["Local Secondary Index<br/>same partition key, different sort key,<br/>created at table creation"]
```

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    REQ["Request with partition key"] --> HASH["Hash function"]
    HASH --> P1[("Partition 1")]
    HASH --> P2[("Partition 2")]
    HASH --> P3[("Partition 3")]
    P1 --- REP1["3 replicas across 3 AZs"]
    P2 --- REP2["3 replicas across 3 AZs"]
    P3 --- REP3["3 replicas across 3 AZs"]
```

| Topic | Key facts |
|---|---|
| Capacity modes | **On-demand** (pay per request, spiky or unknown traffic) and **Provisioned** (RCU and WCU, with auto scaling) |
| Consistency | Eventually consistent reads (default), strongly consistent reads, transactions (ACID across items) |
| Operations | `GetItem`, `PutItem`, `UpdateItem`, `DeleteItem`, `Query` (uses key), `Scan` (reads everything, avoid), `BatchWriteItem`, `TransactWriteItems` |
| Streams | Change data capture, trigger Lambda |
| TTL | Auto-expire items |
| DAX | In-memory cache in front of DynamoDB (microsecond reads) |
| Global Tables | Multi-Region, multi-writer replication |
| Backups | On-demand, point-in-time recovery, export to S3 |
| Hot partition | Uneven key distribution throttles one partition: choose high-cardinality keys |

**Single-table design idea:** store several entity types in one table using composite keys (`PK = CUSTOMER#123`, `SK = ORDER#2026-10-01#9001`) so one `Query` retrieves related items.

### 3.5 Amazon DocumentDB and MongoDB Atlas on AWS

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["Application using MongoDB drivers"] --> D1["Amazon DocumentDB<br/>MongoDB-API compatible,<br/>Aurora-like shared storage"]
    APP --> D2["MongoDB Atlas on AWS<br/>real MongoDB, managed by MongoDB Inc.,<br/>VPC peering or PrivateLink"]
    APP --> D3["MongoDB self-managed on EC2<br/>you run replica set"]
```

| Choice | Best when |
|---|---|
| DocumentDB | You want AWS-native management and MongoDB API compatibility (not 100 percent feature parity) |
| MongoDB Atlas | You need the latest MongoDB features, aggregation, Atlas Search, multi-cloud |
| EC2 self-managed | Special control needs; highest ops burden |

**MongoDB concepts you already know map directly:** replica set (primary plus secondaries), sharded cluster, documents and collections, aggregation pipeline, indexes.

### 3.6 Amazon ElastiCache and MemoryDB

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["Application"] -->|"1. check cache"| EC[("ElastiCache<br/>Redis OSS / Valkey or Memcached")]
    EC -->|"hit: return"| APP
    APP -->|"2. miss: query"| DB[("RDS / Aurora / DynamoDB")]
    DB -->|"3. return data"| APP
    APP -->|"4. store with TTL"| EC
```

- **Cache-aside** pattern shown above. Others: write-through, write-behind, read-through.
- Redis OSS / Valkey supports data structures, persistence, replication, clustering. Memcached is simple and multithreaded.
- **MemoryDB** is a durable Redis-compatible database (multi-AZ transaction log), usable as a primary database.

### 3.7 Amazon Redshift — Data Warehouse

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    BI["BI tools and SQL clients"] --> LN["Leader node<br/>parses, plans, coordinates"]
    LN --> C1["Compute node 1<br/>slices"]
    LN --> C2["Compute node 2<br/>slices"]
    LN --> C3["Compute node N<br/>slices"]
    C1 --- MS[("Redshift Managed Storage")]
    C2 --- MS
    C3 --- MS
    S3[("S3 data lake")] -->|"COPY / UNLOAD"| MS
    S3 -->|"Redshift Spectrum queries S3 in place"| LN
```

- **Columnar, MPP** (massively parallel processing). Choose **distribution style** (KEY, ALL, EVEN, AUTO) and **sort keys** for speed.
- Options: provisioned **RA3** clusters or **Redshift Serverless**.
- Load with `COPY` from S3 (parallel, compressed files).

### 3.8 Lake Analytics: S3, Glue, Athena, Databricks on AWS

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRC["Sources<br/>RDS, Oracle, MongoDB, files, streams"] --> ING["Ingest<br/>DMS, Glue, Kinesis, Python"]
    ING --> RAW[("S3 Bronze<br/>raw")]
    RAW --> SLV[("S3 Silver<br/>cleaned")]
    SLV --> GLD[("S3 Gold<br/>curated Delta tables")]
    GLD --> ATH["Athena<br/>serverless SQL"]
    GLD --> DBX["Databricks<br/>Spark, SQL, ML"]
    GLD --> RSS["Redshift Spectrum"]
    GLU["Glue Data Catalog"] --- ATH
    GLU --- DBX
```

### 3.9 Other AWS Databases to Recognise

| Service | What it is | One-line use |
|---|---|---|
| Neptune | Managed graph (property graph with Gremlin / openCypher, RDF with SPARQL) | Fraud rings, knowledge graphs |
| Keyspaces | Managed Cassandra-compatible | Wide-column, write-heavy |
| Timestream | Time-series | IoT and monitoring data |
| OpenSearch Service | Search and log analytics, vector search | Full-text search, observability |
| Aurora DSQL | Serverless distributed SQL, multi-Region active-active | Very high availability SQL |
| pgvector on RDS / Aurora PostgreSQL | Vector similarity inside PostgreSQL | GenAI retrieval |
| QLDB (ledger) | Reached end of support, check AWS notices | Do not start new work on it |

### 3.10 AWS Database Migration: DMS and SCT

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRC[("Source DB<br/>Oracle on-premises")] --> SCT["SCT<br/>assess and convert schema<br/>and code (PL/SQL to PL/pgSQL)"]
    SCT --> TGT[("Target DB<br/>Aurora PostgreSQL")]
    SRC --> DMS["DMS replication instance<br/>full load plus CDC"]
    DMS --> TGT
    DMS --> VAL["Data validation"]
    TGT --> CUT["Cutover"]
```

| Migration type | Meaning | Tools |
|---|---|---|
| Homogeneous | Same engine (Oracle to RDS Oracle) | Native tools, Data Pump, RMAN, DMS, GoldenGate |
| Heterogeneous | Different engine (Oracle to PostgreSQL) | SCT plus DMS, DMS Schema Conversion |
| Full load | One-time copy | DMS |
| CDC | Continuous change capture to keep in sync until cutover | DMS |
| Large datasets | Offline transfer | Snowball, S3 transfer |

**Migration strategies (the 7 Rs):** rehost, replatform, refactor, repurchase, retire, retain, relocate. Oracle to Aurora PostgreSQL is typically **refactor**, Oracle to RDS Oracle is **replatform**.

### 3.11 Security, Operations and Cost on AWS

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    SEC["Database security on AWS"]
    SEC --> NET["Network: private subnets, security groups, no public IP"]
    SEC --> IAMA["Access: IAM, IAM DB authentication, least privilege"]
    SEC --> ENC["Encryption: KMS at rest, TLS in transit"]
    SEC --> SEC2["Secrets: Secrets Manager rotation"]
    SEC --> AUD["Audit: CloudTrail, database audit logs"]
    SEC --> MON["Monitoring: CloudWatch, Performance Insights, alarms"]
    SEC --> BKP["Backup: AWS Backup, snapshots, cross-Region copy"]
```

**Cost levers:** instance size and family, Reserved Instances / Savings Plans, storage type and IOPS, Multi-AZ, number of replicas, backup retention and snapshots, data transfer, Aurora Serverless for variable load, stopping dev/test databases (RDS can be stopped for up to 7 days at a time).

---

<a id="4-azure-databases-overview"></a>
## 4. Azure Databases (overview)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    AZ["Azure Data Services"]
    AZ --> AR["Relational"]
    AZ --> AN["NoSQL"]
    AZ --> AA["Analytics"]
    AZ --> AM["In-memory"]
    AR --> A1["Azure SQL Database<br/>serverless, hyperscale"]
    AR --> A2["Azure SQL Managed Instance<br/>near 100 percent SQL Server compatible"]
    AR --> A3["Azure Database for PostgreSQL / MySQL<br/>Flexible Server"]
    AR --> A4["Oracle Database@Azure<br/>Oracle Exadata in Azure datacentres"]
    AN --> B1["Cosmos DB<br/>multi-model, global distribution,<br/>5 consistency levels"]
    AA --> C1["Synapse Analytics / Microsoft Fabric"]
    AA --> C2["Azure Databricks"]
    AM --> D1["Azure Cache for Redis"]
```

Key interview points: Cosmos DB **request units (RU/s)**, partition key and **five consistency levels** (strong, bounded staleness, session, consistent prefix, eventual); SQL Managed Instance for lift-and-shift of SQL Server; Azure Database Migration Service.

---

<a id="5-google-cloud-databases-overview"></a>
## 5. Google Cloud Databases (overview)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    GC["Google Cloud Data Services"]
    GC --> GR["Relational"]
    GC --> GN["NoSQL"]
    GC --> GA["Analytics"]
    GC --> GM["In-memory"]
    GR --> G1["Cloud SQL<br/>PostgreSQL, MySQL, SQL Server"]
    GR --> G2["AlloyDB<br/>PostgreSQL-compatible, high performance"]
    GR --> G3["Spanner<br/>globally distributed strongly consistent SQL"]
    GR --> G4["Oracle Database@Google Cloud"]
    GN --> H1["Firestore<br/>document"]
    GN --> H2["Bigtable<br/>wide-column"]
    GA --> I1["BigQuery<br/>serverless warehouse"]
    GM --> J1["Memorystore<br/>Redis, Valkey, Memcached"]
```

Key interview points: **Spanner** (TrueTime, horizontal scale with SQL), **BigQuery** serverless and slot-based pricing, **AlloyDB** columnar engine, Database Migration Service.

---

<a id="6-other-important-platforms"></a>
## 6. Other Important Platforms

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    OCI["Oracle Cloud (OCI)<br/>Autonomous Database,<br/>Exadata Cloud Service,<br/>MySQL HeatWave"]
    DBX["Databricks<br/>lakehouse on AWS, Azure, GCP,<br/>Delta Lake, Unity Catalog"]
    SNF["Snowflake<br/>cloud data warehouse,<br/>separate storage and compute"]
    MDA["MongoDB Atlas<br/>managed MongoDB on all clouds"]
    NEON["Managed PostgreSQL providers<br/>Neon, Supabase, Crunchy"]
```

| Platform | Why it matters in hiring |
|---|---|
| Databricks | Your existing certification; data engineering and lakehouse roles on all clouds |
| Snowflake | Very common for analytics roles; separate storage and compute, virtual warehouses |
| MongoDB Atlas | Standard managed MongoDB offering |
| Oracle OCI / Autonomous DB | Common in Oracle-heavy enterprises; Oracle Database@AWS / Azure / Google Cloud are growing |

---

<a id="7-cross-cloud-equivalence-table"></a>
## 7. Cross-Cloud Equivalence Table

| Need | AWS | Azure | Google Cloud |
|---|---|---|---|
| Managed PostgreSQL / MySQL | RDS, Aurora | Azure Database for PostgreSQL / MySQL | Cloud SQL, AlloyDB |
| SQL Server | RDS for SQL Server | Azure SQL DB, Managed Instance | Cloud SQL for SQL Server |
| Oracle | RDS for Oracle, RDS Custom, Oracle Database@AWS | Oracle Database@Azure | Oracle Database@Google Cloud |
| Global SQL | Aurora Global DB, Aurora DSQL | Azure SQL Hyperscale, Cosmos DB for PostgreSQL | Spanner |
| Key-value / document | DynamoDB | Cosmos DB | Firestore, Bigtable |
| MongoDB-compatible | DocumentDB, Atlas | Cosmos DB for MongoDB, Atlas | Atlas |
| Cassandra-compatible | Keyspaces | Cosmos DB for Cassandra | Bigtable (different API) |
| Graph | Neptune | Cosmos DB Gremlin | (third-party) |
| Cache | ElastiCache, MemoryDB | Azure Cache for Redis | Memorystore |
| Warehouse | Redshift | Synapse, Fabric | BigQuery |
| Lake query | Athena | Synapse serverless, Fabric | BigQuery external tables |
| ETL | Glue | Data Factory | Dataflow, Dataproc |
| Migration | DMS, SCT | Database Migration Service | Database Migration Service |
| Search | OpenSearch Service | Azure AI Search | Vertex AI Search |

---

<a id="8-what-to-know-to-get-the-job"></a>
## 8. What to Know to Get the Job

### 8.1 Priority Tiers (AWS-first path)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    T1["TIER 1: MUST KNOW<br/>RDS and Aurora (PostgreSQL and Oracle),<br/>DynamoDB, DMS and SCT,<br/>HA / DR, security, backup and restore,<br/>performance tuning, cost basics"]
    T2["TIER 2: SHOULD KNOW<br/>Redshift or Snowflake, ElastiCache,<br/>DocumentDB or Atlas, S3 with Glue and Athena,<br/>Databricks on AWS, Terraform or CloudFormation,<br/>CloudWatch and Performance Insights"]
    T3["TIER 3: GOOD TO KNOW<br/>Neptune, Keyspaces, OpenSearch, Aurora DSQL,<br/>vector search with pgvector, Azure and GCP equivalents"]
    T1 --> T2 --> T3
```

### 8.2 What Senior Roles Usually Test

| Area | What you should be able to explain or design |
|---|---|
| Architecture | Choose the right database for a workload and justify it (use the decision flow in 1.2) |
| HA / DR | Multi-AZ vs read replica vs Global Database; RPO and RTO; backup and restore testing |
| Migration | Assessment, SCT conversion issues (PL/SQL, sequences, packages), DMS full load plus CDC, cutover and rollback plan |
| Performance | Execution plans, indexing, wait events, connection pooling, parameter tuning, caching |
| Security | VPC isolation, IAM, KMS, Secrets Manager, audit, least privilege, compliance |
| Cost | Right-sizing, Reserved / Savings Plans, storage and IOPS, replica count, serverless options |
| Automation | Infrastructure as Code, CI/CD for schema changes, Python / CLI scripts |
| Data engineering | Batch vs streaming, medallion architecture, Delta Lake, orchestration |
| Operations | Monitoring, alerting, patching windows, upgrades, incident handling |

### 8.3 Your Existing Skills Mapped to Cloud Equivalents

| You know | Learn next on AWS | Bridge topic |
|---|---|---|
| Oracle PL/SQL | RDS for Oracle, RDS Custom, Oracle to Aurora PostgreSQL migration | PL/SQL to PL/pgSQL conversion, SCT reports |
| PostgreSQL | RDS PostgreSQL, Aurora PostgreSQL, pgvector | Extensions, parameter groups, replication |
| MongoDB | DocumentDB, Atlas on AWS | Compatibility gaps, indexing, sharding vs elastic clusters |
| Databricks | Databricks on AWS with S3, Unity Catalog, Glue integration | IAM roles, cross-account S3 access |
| Migration architecture | DMS, SCT, Migration Hub, 7 Rs | Assessment and wave planning |
| Python | boto3, Lambda, Glue jobs | Automating snapshots, audits, schema deployments |
| Perl | Optional: modernise legacy scripts to Python | Parse and automate legacy batch jobs |

---

<a id="9-learning-roadmap"></a>
## 9. Learning Roadmap

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    W1["Weeks 1-2<br/>AWS basics:<br/>IAM, VPC, EC2, S3,<br/>RDS PostgreSQL lab"] --> W2["Weeks 3-4<br/>Aurora, Multi-AZ,<br/>read replicas,<br/>backup and PITR"]
    W2 --> W3["Weeks 5-6<br/>DynamoDB:<br/>key design, GSIs,<br/>streams, TTL"]
    W3 --> W4["Weeks 7-8<br/>DMS and SCT:<br/>Oracle to PostgreSQL<br/>migration lab"]
    W4 --> W5["Weeks 9-10<br/>Redshift or Snowflake,<br/>S3 plus Athena plus Glue,<br/>Databricks on AWS"]
    W5 --> W6["Weeks 11-12<br/>ElastiCache, DocumentDB,<br/>Terraform, monitoring,<br/>mock interviews"]
```

Optional certification path: **AWS Certified Cloud Practitioner** (optional), **AWS Certified Solutions Architect - Associate**, **AWS Certified Database - Specialty** (check current availability and retirement status on the AWS certification site), and **AWS Certified Data Engineer - Associate** (a good complement to your Databricks certification).

---

<a id="10-practical-primer"></a>
## 10. Practical Primer: Practise Online

### 10.1 Where Can I Practise?

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    P["Practice options"]
    P --> L["Local on your laptop<br/>free, no cloud bill"]
    P --> F["Free tiers and credits<br/>real cloud services"]
    P --> G["Guided labs and workshops<br/>step-by-step, sandboxed"]
    L --> L1["Docker: PostgreSQL, MongoDB, Redis,<br/>Oracle Free, DynamoDB Local"]
    L --> L2["LocalStack: mock AWS services locally"]
    F --> F1["AWS Free Tier / credits"]
    F --> F2["Oracle Cloud Always Free"]
    F --> F3["MongoDB Atlas free M0 cluster"]
    F --> F4["Databricks Free Edition"]
    F --> F5["Azure and Google Cloud free accounts"]
    G --> G1["AWS Workshops (catalog.workshops.aws)"]
    G --> G2["AWS Skill Builder"]
    G --> G3["Cloud-provider sandboxes in training platforms"]
```

| Platform | What you get | Notes |
|---|---|---|
| **Docker on your laptop** | PostgreSQL, MongoDB, Redis, Oracle Free, DynamoDB Local | Zero cost; best for SQL, indexing and data-modelling practice |
| **AWS Free Tier / credits** | RDS, DynamoDB, Lambda, S3, Redshift Serverless, etc. | New-account benefits change over time. **Read the current Free Tier terms** before you start |
| **AWS Workshops** | Guided labs for Aurora, DynamoDB, DMS, Redshift | Use your own account; follow cleanup instructions |
| **Oracle Cloud Free Tier** | Always Free Autonomous Database and compute | Good for Oracle practice in the cloud |
| **MongoDB Atlas M0** | Free shared cluster | Practise Atlas, aggregation, indexes |
| **Databricks Free Edition** | Free workspace for Spark, SQL, Delta | Good for lakehouse practice |
| **Neon / Supabase** | Free PostgreSQL tiers | Quick hosted PostgreSQL |
| **Azure / Google Cloud free accounts** | Cosmos DB free tier, Cloud SQL, BigQuery sandbox | Use later for cross-cloud knowledge |
| **GitHub Codespaces / Cloud Shell** | Browser-based terminal | Useful if you cannot install software locally |

### 10.2 Safe Account Setup (Do This First)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    S1["1. Create AWS account<br/>with a dedicated email"] --> S2["2. Enable MFA on root user"]
    S2 --> S3["3. Create billing budget and alerts<br/>(for example 5 USD and 20 USD)"]
    S3 --> S4["4. Create an admin IAM user or<br/>IAM Identity Center user, stop using root"]
    S4 --> S5["5. Pick ONE Region and stay there<br/>(for example ap-south-1)"]
    S5 --> S6["6. Install AWS CLI and run aws configure"]
    S6 --> S7["7. Tag every lab resource: Project=lab"]
    S7 --> S8["8. Delete resources when done<br/>(cleanup checklist)"]
```

### 10.3 Tools to Install on Your Laptop

| Tool | Purpose |
|---|---|
| Docker Desktop (or Podman) | Run databases locally |
| AWS CLI v2 | Control AWS from terminal |
| `psql` (PostgreSQL client) | Connect to PostgreSQL / Aurora |
| `mongosh` | MongoDB shell |
| `redis-cli` | Redis / ElastiCache |
| SQL Developer or `sqlplus` / SQLcl | Oracle connections |
| DBeaver | Universal GUI for many databases |
| Python 3 plus `boto3`, `psycopg2-binary`, `pymongo`, `redis` | Scripts and automation |
| Terraform (later) | Infrastructure as Code |
| VS Code | Editor with Mermaid, SQL and Docker extensions |

### 10.4 Local Lab: Run Many Databases with Docker Compose

Save as `docker-compose.yml` and run `docker compose up -d`.

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: labpass
      POSTGRES_DB: labdb
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]

  mongo:
    image: mongo:7
    ports: ["27017:27017"]
    volumes: ["mongodata:/data/db"]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  dynamodb-local:
    image: amazon/dynamodb-local
    command: "-jar DynamoDBLocal.jar -sharedDb"
    ports: ["8000:8000"]

  oracle:
    image: gvenzl/oracle-free:slim
    environment:
      ORACLE_PASSWORD: labpass
    ports: ["1521:1521"]
    volumes: ["oradata:/opt/oracle/oradata"]

volumes:
  pgdata:
  mongodata:
  oradata:
```

Connect:

```bash
psql -h localhost -U postgres -d labdb               # password: labpass
mongosh "mongodb://localhost:27017"
redis-cli -h localhost -p 6379
sqlplus system/labpass@localhost:1521/FREEPDB1       # Oracle Free
aws dynamodb list-tables --endpoint-url http://localhost:8000 --region ap-south-1
```

For `aws` against DynamoDB Local, set dummy credentials (`aws configure` with any values) if you have none.

### 10.5 Cost-Control and Cleanup Checklist

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Before: budget alert<br/>and MFA"] --> B["During: smallest instance sizes,<br/>single AZ unless testing Multi-AZ"]
    B --> C["After each lab: delete"]
    C --> D["Check Billing and Cost Explorer next day"]
```

| Resource | Why it surprises people | Cleanup |
|---|---|---|
| RDS / Aurora instances | Billed per hour even when idle; manual snapshots persist | Delete instance, delete snapshots, skip final snapshot in labs |
| NAT Gateway | Hourly plus data charges | Delete after the lab |
| Elastic IPs and public IPv4 | Charged hourly | Release |
| EBS volumes and snapshots | Billed after instance deletion | Delete unattached volumes and old snapshots |
| Redshift clusters | Provisioned clusters bill continuously | Pause or delete (Serverless bills on usage) |
| DMS replication instance | Billed hourly | Delete after migration lab |
| DynamoDB provisioned capacity | Charged even if unused | Use on-demand mode for labs |
| ElastiCache | Hourly per node | Delete the cluster |

Always search for leftovers using **Resource Explorer** or **Cost Explorer grouped by service**.

---

<a id="11-hands-on-labs"></a>
## 11. Hands-on Labs (with commands)

### 11.0 Lab Overview

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    L1["Lab 1: RDS PostgreSQL basics"] --> L2["Lab 2: Multi-AZ failover and read replica"]
    L2 --> L3["Lab 3: Snapshots and point-in-time restore"]
    L3 --> L4["Lab 4: DynamoDB table design"]
    L4 --> L5["Lab 5: Cache-aside with ElastiCache"]
    L5 --> L6["Lab 6: Oracle to PostgreSQL migration with SCT and DMS"]
    L6 --> L7["Lab 7: S3 plus Athena and Redshift Serverless"]
    L7 --> L8["Lab 8: Databricks on cloud data"]
```

### Lab 1 — RDS PostgreSQL Basics

**Goal:** launch, connect, create schema, observe metrics.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    YOU["Your laptop or EC2 / CloudShell"] -->|"psql, port 5432"| SG["Security group<br/>allow only your IP/32 or app SG"]
    SG --> DB[("RDS PostgreSQL<br/>db.t4g.micro, gp3 20 GiB")]
```

```bash
aws rds create-db-instance \
  --db-instance-identifier lab-pg \
  --db-instance-class db.t4g.micro \
  --engine postgres \
  --allocated-storage 20 --storage-type gp3 \
  --master-username labadmin \
  --manage-master-user-password \
  --backup-retention-period 1 \
  --tags Key=Project,Value=lab

aws rds wait db-instance-available --db-instance-identifier lab-pg
aws rds describe-db-instances --db-instance-identifier lab-pg \
  --query "DBInstances[0].Endpoint.Address"
```

`--manage-master-user-password` stores the password in Secrets Manager. Retrieve it from the console or CLI. For a quick lab you may instead use `--master-user-password`.

For connectivity from your laptop the instance must be **publicly accessible** with a security group limited to your IP. A safer approach is to connect from an EC2 instance or AWS CloudShell in the same VPC.

```sql
CREATE TABLE customers (id serial PRIMARY KEY, name text, city text);
CREATE TABLE orders (id serial PRIMARY KEY, customer_id int REFERENCES customers(id),
                     amount numeric(10,2), created_at timestamptz DEFAULT now());
INSERT INTO customers (name, city) VALUES ('Asha','Pune'), ('Ravi','Mumbai');
INSERT INTO orders (customer_id, amount) VALUES (1, 2500), (1, 900), (2, 4100);
EXPLAIN ANALYZE SELECT c.name, sum(o.amount) FROM customers c
JOIN orders o ON o.customer_id = c.id GROUP BY c.name;
```

**Observe:** CloudWatch metrics, Performance Insights, parameter group, maintenance window.

### Lab 2 — Multi-AZ Failover and Read Replica

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    S1["1. Modify instance to Multi-AZ"] --> S2["2. Reboot with failover"]
    S2 --> S3["3. Watch endpoint stay the same,<br/>AZ change"]
    S3 --> S4["4. Create read replica"]
    S4 --> S5["5. Write on primary, read on replica,<br/>measure lag"]
    S5 --> S6["6. Promote replica, observe it becomes standalone"]
```

```bash
aws rds modify-db-instance --db-instance-identifier lab-pg --multi-az --apply-immediately
aws rds reboot-db-instance --db-instance-identifier lab-pg --force-failover
aws rds create-db-instance-read-replica \
  --db-instance-identifier lab-pg-ro --source-db-instance-identifier lab-pg
aws rds promote-read-replica --db-instance-identifier lab-pg-ro
```

### Lab 3 — Snapshots and Point-in-Time Restore

```bash
aws rds create-db-snapshot --db-instance-identifier lab-pg --db-snapshot-identifier lab-pg-snap1
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier lab-pg-restored --db-snapshot-identifier lab-pg-snap1
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier lab-pg \
  --target-db-instance-identifier lab-pg-pitr \
  --restore-time 2026-10-02T10:00:00Z
```

**Observe:** a restore always creates a **new instance with a new endpoint**.

### Lab 4 — DynamoDB Table Design

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["List access patterns first"] --> B["Choose partition and sort key"]
    B --> C["Create table (on-demand)"]
    C --> D["PutItem, GetItem, Query"]
    D --> E["Add GSI for second access pattern"]
    E --> F["Enable TTL and Streams"]
```

Add `--endpoint-url http://localhost:8000` to every command to use DynamoDB Local.

```bash
aws dynamodb create-table --table-name Orders \
  --attribute-definitions AttributeName=CustomerId,AttributeType=S AttributeName=OrderId,AttributeType=S \
  --key-schema AttributeName=CustomerId,KeyType=HASH AttributeName=OrderId,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

aws dynamodb put-item --table-name Orders \
  --item '{"CustomerId":{"S":"C1"},"OrderId":{"S":"O1001"},"Amount":{"N":"2500"}}'

aws dynamodb query --table-name Orders \
  --key-condition-expression "CustomerId = :c" \
  --expression-attribute-values '{":c":{"S":"C1"}}'
```

Python (boto3):

```python
import boto3
ddb = boto3.resource("dynamodb")          # add endpoint_url="http://localhost:8000" for local
t = ddb.Table("Orders")
t.put_item(Item={"CustomerId": "C1", "OrderId": "O1002", "Amount": 900})
print(t.query(KeyConditionExpression=boto3.dynamodb.conditions.Key("CustomerId").eq("C1"))["Items"])
```

**Think:** why is `Scan` expensive? What happens if one `CustomerId` receives all traffic?

### Lab 5 — Cache-Aside with Redis

Use local Redis first, then ElastiCache.

```python
import json, redis, psycopg2
r = redis.Redis(host="localhost", port=6379, decode_responses=True)
conn = psycopg2.connect(host="localhost", user="postgres", password="labpass", dbname="labdb")

def get_customer(cid):
    key = f"customer:{cid}"
    cached = r.get(key)
    if cached:
        return json.loads(cached)                 # cache hit
    with conn.cursor() as cur:                    # cache miss
        cur.execute("SELECT id, name, city FROM customers WHERE id=%s", (cid,))
        row = cur.fetchone()
    data = {"id": row[0], "name": row[1], "city": row[2]}
    r.setex(key, 60, json.dumps(data))            # TTL 60 seconds
    return data
```

### Lab 6 — Oracle to PostgreSQL Migration (SCT plus DMS)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    M1["1. Source: Oracle Free in Docker<br/>load sample HR schema"] --> M2["2. Run SCT assessment report<br/>(effort and unsupported objects)"]
    M2 --> M3["3. Convert schema to PostgreSQL"]
    M3 --> M4["4. Fix PL/SQL conversion issues manually"]
    M4 --> M5["5. Create DMS source and target endpoints"]
    M5 --> M6["6. Run full load plus CDC task"]
    M6 --> M7["7. Validate row counts and data"]
    M7 --> M8["8. Plan cutover and rollback"]
```

Tips: the DMS replication instance must reach both source and target (use a VPC and, for local Oracle, a public tunnel or an Oracle on EC2 / Oracle Cloud instance). Use small sample schemas. AWS also publishes migration workshops that give you ready-made source databases.

Typical conversion topics: `NUMBER` to `numeric`, `VARCHAR2` to `varchar`, `DATE` to `timestamp`, sequences, packages to schemas / functions, `ROWNUM` to `LIMIT`, `NVL` to `COALESCE`, empty string vs NULL behaviour, autonomous transactions.

### Lab 7 — S3 plus Athena and Redshift Serverless

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    CSV["Sample CSV or Parquet files"] --> S3[("S3 bucket")]
    S3 --> GL["Glue crawler creates catalog table"]
    GL --> ATH["Athena SQL queries"]
    S3 --> RSC["Redshift Serverless COPY"]
    RSC --> RSQ["Redshift SQL queries"]
```

```sql
-- Athena (after a Glue crawler or manual table)
SELECT city, count(*) AS orders, sum(amount) AS revenue
FROM sales_db.orders GROUP BY city ORDER BY revenue DESC;

-- Redshift
COPY orders FROM 's3://my-lab-bucket/orders/'
IAM_ROLE 'arn:aws:iam::<account-id>:role/RedshiftCopyRole'
FORMAT AS CSV IGNOREHEADER 1;
```

### Lab 8 — Databricks on Cloud Data

Use Databricks Free Edition (or your company / training workspace).

```python
df = spark.read.csv("/Volumes/main/default/lab/orders.csv", header=True, inferSchema=True)
df.write.format("delta").mode("overwrite").saveAsTable("main.default.orders_delta")
spark.sql("SELECT city, sum(amount) FROM main.default.orders_delta GROUP BY city").show()
```

Practise: Bronze / Silver / Gold layers, Delta time travel (`VERSION AS OF`), `MERGE INTO`, and connecting Databricks to S3.

### Lab Cleanup (run after each session)

```bash
aws rds delete-db-instance --db-instance-identifier lab-pg-ro --skip-final-snapshot
aws rds delete-db-instance --db-instance-identifier lab-pg --skip-final-snapshot --delete-automated-backups
aws rds delete-db-snapshot --db-snapshot-identifier lab-pg-snap1
aws dynamodb delete-table --table-name Orders
aws s3 rb s3://my-lab-bucket --force
```

---

<a id="12-interview-question-bank"></a>
## 12. Interview Question Bank

**Architecture and selection**
1. When would you choose DynamoDB over Aurora? When Aurora over RDS PostgreSQL?
2. Design a database layer for an e-commerce site with 10 million users. Which data goes where?
3. How do you decide between DocumentDB and MongoDB Atlas?

**HA / DR**
4. Explain Multi-AZ vs read replica. Which one helps with read scaling? Which is synchronous?
5. What are RPO and RTO? Design DR for a Tier-1 Oracle database in AWS.
6. How does Aurora achieve fast failover and durability?

**Migration**
7. Outline the steps to migrate a 2 TB Oracle database to Aurora PostgreSQL with minimal downtime.
8. What does SCT not convert automatically? How do you handle PL/SQL packages?
9. How do you validate data after a DMS migration?

**Performance and operations**
10. A query slowed after migration. What do you check first (plans, statistics, indexes, parameters, instance class, IOPS)?
11. What is connection pooling, and when would you use RDS Proxy?
12. How do you handle a hot partition in DynamoDB?

**Security and cost**
13. How would you secure a database in AWS end to end?
14. Name five ways to cut the cost of a database estate without hurting reliability.

**Data platform**
15. Explain the medallion architecture and Delta Lake benefits (ACID on a data lake, time travel).
16. Redshift vs Athena vs Databricks SQL: when would you use each?

---

### Suggested Next Files

Deep dives you can ask for next: **Aurora and RDS internals**, **DynamoDB single-table design**, **Oracle to PostgreSQL migration playbook**, **Azure databases (Cosmos DB, SQL MI)**, **Google Cloud databases (Spanner, AlloyDB, BigQuery)**, **Redshift tuning**, **Terraform for databases**.

*Notes: Cloud services, limits, free-tier offers and pricing change often. Verify current details (Free Tier terms, Timestream and QLDB availability, certification status, Aurora Serverless and Redshift Serverless minimums) in the official documentation before relying on them.*
