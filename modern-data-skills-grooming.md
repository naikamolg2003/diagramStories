# Modern Data Skills Grooming Guide

Built around your resume: Oracle / PL/SQL, PostgreSQL, MongoDB, Databricks, Python, migration architecture.
Goal: be able to explain, trade off and demo each skill in a senior architect interview.

## 0. Your target picture (know this diagram cold)

```
+----------+    +-----------+    +---------+    +---------+    +--------+
| Oracle / |    | Ingest    |    | Bronze  |    | Silver  |    | Gold   |
| MSSQL    | -> | (CDC or   | -> | raw     | -> | cleaned | -> | marts  | -> BI / ML
| legacy   |    |  batch)   |    | Delta   |    | modeled |    | KPIs   |
+----------+    +-----------+    +---------+    +---------+    +--------+
                      Governance: Unity Catalog, lineage, access
```

Say it in one line: "Migrate the transactional system safely, and stream or batch its data into a governed lakehouse for analytics."

## 1. Databricks and lakehouse (certified, so expect depth questions)

Know:
- Lakehouse vs warehouse vs lake, and why Delta Lake adds ACID, time travel and schema enforcement
- Medallion layers (bronze, silver, gold) and what belongs in each
- Spark basics: partitions, shuffle, broadcast joins, skew, why small files hurt
- Auto Loader, Delta Live Tables (or Lakeflow pipelines), Workflows for scheduling
- Unity Catalog: catalogs, schemas, permissions, lineage
- Optimization: OPTIMIZE, Z-ordering or liquid clustering, VACUUM, partition choice

Interview line: "I choose partitions and clustering from query patterns, and I avoid over-partitioning because it creates small files."

Lab (1 week): ingest a CSV and a database table into bronze, clean to silver with PySpark, aggregate to gold, then run OPTIMIZE and compare query time.

## 2. PostgreSQL as a migration target (high-value for you)

Know the Oracle to PostgreSQL gaps:
- Data types: NUMBER, VARCHAR2, DATE (Oracle DATE has time), CLOB
- PL/SQL to PL/pgSQL: packages (no direct equivalent, use schemas), autonomous transactions, exceptions, sequences
- Concepts: MVCC, VACUUM and autovacuum, WAL, indexing options (B-tree, GIN, BRIN), partitioning, extensions
- Tools: ora2pg, AWS SCT and DMS, pg_dump / pg_restore, logical replication

Interview line: "The risky part of an Oracle-to-Postgres move is not the data, it is the PL/SQL, so I assess code complexity first."

Lab (1 week): convert a small Oracle schema with ora2pg, fix what fails, validate row counts and checksums, compare a query plan.

## 3. MongoDB (you have tuning and replication experience)

Know:
- Document modeling: embed vs reference, and when each wins
- Indexes (compound, partial, TTL), explain plans, covered queries
- Replica sets (election, write concern, read preference) and sharding (shard key choice, hot shards)
- When MongoDB is the right answer, and when a relational or lakehouse design is better

Interview line: "I pick NoSQL when the access pattern is document-shaped and schema varies, not just because it scales."

Lab: model one order system both relational and document style, and write down the trade-offs.

## 4. Python for architects

Know enough to build and explain:
- Data validation scripts (row counts, checksums, column-level comparisons)
- PySpark DataFrame basics, pandas for small checks
- Simple orchestration logic and error handling
- Using Python to automate migration assessment (inventory objects, parse dependencies)

Lab: write one reusable source-vs-target reconciliation script and keep it in your GitHub.

## 5. Migration tooling and patterns (your strongest area, make it modern)

- Oracle: Data Pump, GoldenGate (CDC), Zero Downtime Migration (ZDM) on OCI
- AWS: DMS and SCT; know full load plus CDC
- Strategies: rehost, replatform, refactor; big-bang vs phased; parallel run
- Validation, rollback and cutover planning

Interview line: "I choose CDC when downtime must be minutes, and batch when a maintenance window is acceptable."

## 6. Modern data vocabulary you must be fluent in

| Term | One-line meaning |
|---|---|
| ELT vs ETL | Load first and transform in the platform, vs transform before loading |
| CDC | Capturing row changes from the source log to keep the target in sync |
| Streaming vs batch | Continuous low-latency processing vs scheduled bulk loads |
| Data mesh | Domain-owned data products with central governance standards |
| Data contract | Agreed schema and quality guarantees between producer and consumer |
| dbt | SQL-based transformation tool with testing and lineage |
| Open table formats | Delta, Iceberg, Hudi: ACID tables on object storage |
| FinOps | Managing and forecasting cloud cost |

## 7. Four-week plan (about 10 hours a week)

| Week | Focus | Output |
|---|---|---|
| 1 | Databricks medallion lab | Notebook plus README |
| 2 | Oracle to PostgreSQL conversion lab | Conversion notes and validation script |
| 3 | AWS or OCI migration lab (DMS or ZDM concepts, free tier) | Short architecture write-up with cost estimate |
| 4 | MongoDB modeling, vocabulary and mock interview | Ten practiced answers |

## 8. How to talk about it honestly

- Production experience: Oracle, MSSQL migrations, PL/SQL, MongoDB tuning
- Certified and lab-practiced: Databricks, cloud services
- Say: "I led this in production on Oracle and built the equivalent in a lab on Databricks." That is credible and strong.

## 9. Self-check questions

1. Why Delta over plain Parquet?
2. How would you handle a 2 TB Oracle table with a 30-minute cutover window?
3. What breaks when converting PL/SQL packages to PostgreSQL?
4. Embed or reference in MongoDB for an order with line items?
5. Where do data quality checks sit in the medallion flow?
6. How do you estimate the monthly cost of a lakehouse?
