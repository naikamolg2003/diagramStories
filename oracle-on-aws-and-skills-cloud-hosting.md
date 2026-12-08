# Oracle Database in the Cloud — AWS Visual Guide

> All diagrams are plain grayscale with solid lines only (Mermaid `neutral` theme, no colors, no dashed lines). Diagrams are written in **Mermaid**. They render in GitHub, GitLab, VS Code (Markdown Preview Mermaid Support), Obsidian, Notion and most modern Markdown viewers.

---

## 0. Executive Summary

- **AWS** provides on-demand, pay-as-you-go infrastructure (compute, storage, networking, databases) so teams spend less time on hardware and more on the business.
- **Oracle runs on AWS** either self-managed on **EC2 + EBS + S3**, or managed through **Amazon RDS for Oracle**. Licenses are portable (BYOL) or pay-as-you-go.
- **Core building blocks:** EC2 (compute), EBS (block disks), S3 (object storage/backups), VPC (private network), SQS, SimpleDB, CloudFront.
- **Top use cases:** Dev/Test sandboxes, steady-state production, elastic workloads, backup to S3, and standby/DR on EC2.
- **Your skills map cleanly to AWS:** Oracle PL/SQL → EC2/RDS Oracle; PostgreSQL → RDS/Aurora; MongoDB → Atlas/DocumentDB; Databricks → Databricks on AWS (S3 + EC2); Python/Perl → Lambda/EC2/Glue; Migration Architecture → AWS DMS + SCT.

---

## 1. Cloud Computing Attributes

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    ROOT["Cloud Computing"]
    ROOT --> A["Focus on needs"]
    ROOT --> B["On-Demand Provisioning"]
    ROOT --> C["Scalability"]
    ROOT --> D["No Up-Front Costs"]
    ROOT --> E["Efficiency of Experts"]
    A --> A1["Not hardware specs"]
    A --> A2["Resources change as needs change"]
    B --> B1["Ask for what you need"]
    B --> B2["Exactly when you need it"]
    B --> B3["Pay only for what you use"]
    C --> C1["Scale up or down"]
    C --> C2["Based on usage"]
    D --> D1["No contracts"]
    D --> D2["No long-term commitment"]
    E --> E1["Skills and knowledge"]
    E --> E2["Resources of experts"]
```

---

## 2. On-Premise vs AWS Cloud — Where Your Time Goes

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph ONP["On-Premise Infrastructure"]
        A1["Your business: 30%"]
        A2["Managing the heavy lifting: 70%"]
    end
    subgraph AWSC["AWS Cloud Infrastructure"]
        B1["Your business, more time: 70%"]
        B2["Configuring cloud assets: 30%"]
    end
    ONP -->|"Move to AWS"| AWSC
```

---

## 3. Amazon Web Services — Core Services Map

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    AWS(("Amazon Web Services"))
    AWS --> S3["1. S3<br/>Simple Storage Service<br/>(object storage, backups)"]
    AWS --> EC2["2. EC2<br/>Elastic Compute Cloud<br/>(virtual servers)"]
    AWS --> EBS["3. EBS<br/>Elastic Block Store<br/>(disks for EC2)"]
    AWS --> SDB["4. SimpleDB<br/>(simple NoSQL store)"]
    AWS --> CF["5. CloudFront<br/>(content delivery / CDN)"]
    AWS --> SQS["6. SQS<br/>Simple Queue Service<br/>(messaging)"]
    EC2 --- EBS
    EC2 -->|"snapshots / backups"| S3
```

---

## 4. Oracle + AWS Partnership

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    DEV["Developer / DBA"] --> START["Launch Oracle software<br/>on Amazon EC2<br/>in minutes"]
    START --> M1["Pay only<br/>infrastructure charges"]
    START --> M2["Pay-as-you-go<br/>Oracle SaaS for ISVs<br/>monthly licensing"]
    START --> M3["Portable<br/>Oracle licenses (BYOL)"]
```

### Deployment options for Oracle on AWS

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    O["Oracle Database on AWS"]
    O --> SELF["Self-managed<br/>Oracle on EC2 + EBS"]
    O --> MGD["Managed<br/>Amazon RDS for Oracle"]
    SELF --> S1["Full OS and DB control<br/>RAC-like custom setups, custom patches"]
    MGD --> M1["Automated backups, patching,<br/>Multi-AZ failover"]
```

---

## 5. Oracle on AWS — Use Cases

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    UC(("Oracle on AWS<br/>Use Cases"))
    UC --> A["Proof of Concept /<br/>Dev, Test, Sandboxes"]
    UC --> B["Steady-State Usage"]
    UC --> C["On-Demand Usage<br/>scale instances up/down<br/>for variable workloads"]
    UC --> D["Backup and Recovery<br/>Production DB → S3"]
    UC --> E["Database Recovery<br/>Standby on EC2"]
```

### Backup and DR pattern

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    PROD[("Production Oracle DB<br/>EC2 + EBS")] -->|"RMAN / backup"| S3[("Amazon S3<br/>Backups")]
    PROD -->|"Data Guard / log shipping"| STBY[("Standby Oracle<br/>on EC2 - other AZ")]
    S3 -->|Restore| PROD
    STBY -->|Failover| APP["Application"]
```

---

## 6. EC2 — What and Why

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    ROOT["Amazon EC2"]
    ROOT --> W["What it is"]
    ROOT --> Y["Why EC2"]
    W --> W1["Hardware as a Service"]
    W --> W2["On demand"]
    W --> W3["Elastic: scales up and down"]
    W --> W4["Thousands of instances"]
    W --> W5["Multiple availability zones"]
    W --> W6["EU and US locations"]
    W --> W7["Pay for only what you use"]
    Y --> Y1["Business agility"]
    Y --> Y2["Lower risk"]
    Y --> Y3["Reliability"]
    Y --> Y4["Core competency focus"]
    Y --> Y5["ROI"]
```

### AMI → Instances (1-to-many)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    AMI["AMI<br/>Amazon Machine Image<br/>(OS + software template)"] --> I1["Instance 1"]
    AMI --> I2["Instance 2"]
    AMI --> I3["Instance N"]
```

---

## 7. EC2 Instance Lifecycle

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S0["1. Run instances<br/>call to cloud: choose AMI,<br/>number of instances, security groups"] --> S1["2. Launch initiated<br/>AMI copied from S3,<br/>parameters assigned"]
    S1 --> S2["3. Instance running<br/>attach EBS storage,<br/>assign Elastic IP"]
    S2 --> S3["4. Instance shutting down<br/>IP and storage auto-detached"]
    S3 --> S4["5. Instance terminated"]
```

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    U["You"] -->|"1. RunInstances: AMI, count, security group"| API["AWS API"]
    API -->|"2. Fetch AMI"| AS3["S3 (AMI store)"]
    AS3 -->|"3. Copy image, assign parameters"| EC2["EC2 Instance"]
    EC2 -->|"4. Instance running"| U
    U -->|"5. Attach storage"| EBS["EBS Volume"]
    U -->|"6. Assign Elastic IP"| EC2
    U -->|"7. Shutdown or terminate"| EC2
    EC2 -->|"8. Resources detached, terminated"| U
```

---

## 8. Amazon VPC Architecture

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    CN["Customer Network"] -->|"Secure VPN over Internet"| VGW["VPN Gateway"]
    VGW --> RT["Router"]
    subgraph VPC["Customer's isolated AWS resources (VPC)"]
        RT --> SN1["Subnet A"]
        RT --> SN2["Subnet B"]
        SN1 --> E1["EC2 instances (many)"]
        SN2 --> E2["EC2 instances (many)"]
    end
    E1 --> S3[("Amazon S3")]
    E2 --> S3
```

---

## 9. EC2 Instance Types and Pricing Factors

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    T["EC2 Instance Types"]
    T --> S["Standard: Small, Large, Extra Large"]
    T --> H["High-CPU On-Demand: Medium, Extra Large"]
    T --> P["Compare by"]
    P --> P1["Hourly price"]
    P --> P2["1-year reserved price"]
    P --> P3["Memory"]
    P --> P4["Virtual cores"]
    P --> P5["Storage"]
```

---

## 10. Your Skills → How They Are Cloud Hosted

### 10.1 Overview map

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    YOU(("Your Skills"))
    YOU --> ORA["Oracle PL/SQL"]
    YOU --> MDB["MongoDB"]
    YOU --> DBX["Databricks"]
    YOU --> MIG["Migration Architecture"]
    YOU --> PG["PostgreSQL"]
    YOU --> PY["Python"]
    YOU --> PL["Perl"]

    ORA --> ORA1["Oracle on EC2 + EBS<br/>or Amazon RDS for Oracle"]
    MDB --> MDB1["MongoDB Atlas on AWS<br/>or Amazon DocumentDB<br/>or self-managed on EC2"]
    DBX --> DBX1["Databricks on AWS<br/>clusters on EC2, data lake on S3"]
    MIG --> MIG1["AWS DMS + Schema Conversion Tool<br/>Migration Hub"]
    PG --> PG1["Amazon RDS PostgreSQL<br/>or Aurora PostgreSQL"]
    PY --> PY1["Lambda, Glue, EC2<br/>boto3 SDK"]
    PL --> PL1["Perl scripts on EC2 / cron<br/>or Lambda custom runtime"]
```

### 10.2 Quick reference table

| Skill | AWS hosting options | Key AWS services | Typical use |
|---|---|---|---|
| Oracle PL/SQL | Self-managed on EC2, or RDS for Oracle | EC2, EBS, S3, RDS, VPC | Stored procedures, packages, enterprise OLTP |
| MongoDB | Atlas on AWS, DocumentDB (MongoDB-compatible), or EC2 | EC2, EBS, DocumentDB, VPC peering | Document store, flexible-schema apps |
| Databricks | Databricks on AWS | S3 (Delta Lake), EC2 (clusters), IAM, VPC | Data engineering, lakehouse, ML |
| Migration Architecture | Managed migration services | DMS, SCT, Migration Hub, S3, Snowball | On-prem to cloud, Oracle to PostgreSQL |
| PostgreSQL | RDS or Aurora | RDS, Aurora, EC2, S3 | Open-source relational workloads |
| Python | Serverless or server | Lambda, Glue, EC2, Step Functions, boto3 | ETL, automation, APIs |
| Perl | Server-based scripts | EC2, cron, Systems Manager, Lambda (custom runtime) | Legacy text processing, batch jobs |

### 10.3 Oracle PL/SQL hosting

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["Apps / PL/SQL clients"] --> VPC
    subgraph VPC["VPC"]
        direction TB
        subgraph AZ1["Availability Zone 1"]
            P[("Oracle Primary<br/>EC2 + EBS")]
        end
        subgraph AZ2["Availability Zone 2"]
            S[("Oracle Standby<br/>EC2 + EBS")]
        end
        P -->|Data Guard| S
    end
    P -->|RMAN backups| S3[("S3")]
```

### 10.4 MongoDB hosting

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["Application"] --> VPC
    subgraph VPC["VPC"]
        direction TB
        PR[("Primary<br/>EC2/Atlas")] --- SE1[("Secondary")]
        PR --- SE2[("Secondary")]
    end
    PR -->|Snapshots| S3[("S3")]
```

### 10.5 Databricks on AWS

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRC["Sources<br/>Oracle, PostgreSQL, MongoDB, files"] --> ING["Ingest<br/>DMS / Python / Auto Loader"]
    ING --> S3[("S3 Data Lake<br/>Bronze / Silver / Gold Delta tables")]
    S3 <--> DBX["Databricks clusters<br/>(EC2 in your VPC)"]
    DBX --> BI["BI / Reports / ML models"]
```

### 10.6 Migration Architecture (on-prem → AWS)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRCDB[("On-prem Oracle DB")] --> ASSESS["1. Assess<br/>Migration Hub, SCT report"]
    ASSESS --> CONV["2. Convert schema<br/>SCT (Oracle to PostgreSQL if needed)"]
    CONV --> FULL["3. Full load<br/>DMS replication instance"]
    FULL --> CDC["4. Ongoing sync<br/>DMS CDC"]
    CDC --> TEST["5. Validate and test"]
    TEST --> CUT["6. Cutover"]
    CUT --> TGT[("Target on AWS<br/>RDS Oracle / RDS or Aurora PostgreSQL")]
```

### 10.7 PostgreSQL hosting

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    APP["Application"] --> W[("RDS / Aurora PostgreSQL<br/>Writer - AZ1")]
    W -->|Replication| R[("Read Replica - AZ2")]
    W -->|Automated backups| S3[("S3")]
    APP -->|reads| R
```

### 10.8 Python and Perl automation

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    EV["Triggers<br/>EventBridge schedule, S3 upload, SQS message"] --> L["AWS Lambda<br/>Python functions"]
    EV --> G["AWS Glue<br/>Python ETL jobs"]
    CRON["cron on EC2"] --> PLS["Perl batch scripts"]
    L --> DBS[("Databases<br/>Oracle / PostgreSQL / MongoDB")]
    G --> DBS
    PLS --> DBS
    L --> S3[("S3")]
    G --> S3
```

---

## 11. End-to-End Reference Architecture (All Skills Together)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    USERS["Users / Apps"] --> CFN["CloudFront (CDN)"]
    CFN --> APPT["App tier on EC2<br/>Python / Perl services"]
    APPT --> SQSQ["SQS queue"]
    SQSQ --> WRK["Workers<br/>Lambda / EC2 (Python)"]

    subgraph DATA["Data tier inside VPC"]
        ORA[("Oracle PL/SQL<br/>EC2 or RDS")]
        PGS[("PostgreSQL<br/>RDS / Aurora")]
        MNG[("MongoDB<br/>Atlas / DocumentDB / EC2")]
    end

    APPT --> ORA
    APPT --> PGS
    APPT --> MNG
    WRK --> ORA
    WRK --> PGS

    ORA -->|backup| S3[("S3")]
    PGS -->|backup| S3
    MNG -->|backup| S3

    DMS["AWS DMS<br/>Migration Architecture"] --> ORA
    DMS --> PGS

    S3 --> DBX["Databricks on AWS<br/>analytics and ML"]
    DBX --> BI["Dashboards"]

    CORP["Corporate network"] -->|"Secure VPN"| DATA
```

---

## 12. Suggested Learning Path

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["AWS fundamentals<br/>EC2, S3, EBS, VPC, IAM"] --> B["Databases on AWS<br/>RDS Oracle, RDS/Aurora PostgreSQL, DocumentDB"]
    B --> C["Migration<br/>DMS + SCT"]
    C --> D["Data platform<br/>S3 + Databricks on AWS"]
    D --> E["Automation<br/>Python on Lambda/Glue"]
    E --> F["Certification<br/>AWS Solutions Architect / Database Specialty"]
```

---

*Notes: AWS service names and features evolve; verify current details (for example SimpleDB's status and RDS Oracle licensing options) in the AWS documentation before using this in a formal document.*
