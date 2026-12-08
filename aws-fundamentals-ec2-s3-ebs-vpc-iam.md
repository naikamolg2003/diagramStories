# AWS Fundamentals — EC2, S3, EBS, VPC, IAM

A pictorial study guide. All diagrams are plain black-and-white (Mermaid with the `neutral` theme, no fill colors).

> **Viewing tip:** Diagrams render in GitHub, GitLab, Obsidian, VS Code (with a Mermaid Markdown preview extension) and most Markdown tools. In a plain text editor you will only see the diagram source.

---

## Contents

1. [Foundations: Global Infrastructure and Shared Responsibility](#1-foundations)
2. [IAM — Identity and Access Management](#2-iam)
3. [VPC — Virtual Private Cloud](#3-vpc)
4. [EC2 — Elastic Compute Cloud](#4-ec2)
5. [EBS — Elastic Block Store](#5-ebs)
6. [S3 — Simple Storage Service](#6-s3)
7. [Putting It All Together](#7-putting-it-all-together)
8. [Comparison Tables and Cheat Sheet](#8-comparison-tables-and-cheat-sheet)
9. [Hands-on Labs](#9-hands-on-labs)
10. [Self-Check Questions](#10-self-check-questions)

---

## 0. Executive Summary

| Service | One-line meaning | Think of it as |
|---|---|---|
| **IAM** | Who can do what on which AWS resource | Security guard plus rulebook |
| **VPC** | Your private, isolated network in AWS | Your own data-center network |
| **EC2** | Virtual servers | The computer |
| **EBS** | Network-attached block disks for EC2 | The hard disk |
| **S3** | Unlimited object storage over HTTP | The file warehouse |

Dependency order for learning: **IAM -> VPC -> EC2 -> EBS -> S3**.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    IAM["IAM<br/>permissions for everything"] --> VPC["VPC<br/>network boundary"]
    VPC --> EC2["EC2<br/>compute inside subnets"]
    EC2 --> EBS["EBS<br/>block disks"]
    EC2 --> S3["S3<br/>object storage"]
    IAM -.-> EC2
    IAM -.-> S3
```

---

<a id="1-foundations"></a>
## 1. Foundations

### 1.1 AWS Global Infrastructure

- **Region**: a geographic area (for example Mumbai `ap-south-1`, N. Virginia `us-east-1`). Regions are fully isolated from each other.
- **Availability Zone (AZ)**: one or more separate data centers inside a Region, with independent power, cooling and networking, linked by low-latency fiber. Named like `ap-south-1a`.
- **Edge Location**: points of presence used by CloudFront (CDN) and Route 53 to serve content close to users.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    G["AWS Global Infrastructure"]
    G --> R1["Region: ap-south-1 (Mumbai)"]
    G --> R2["Region: us-east-1 (N. Virginia)"]
    G --> E["Edge Locations<br/>(CloudFront, Route 53)"]
    R1 --> A1["AZ a<br/>Data Center(s)"]
    R1 --> A2["AZ b<br/>Data Center(s)"]
    R1 --> A3["AZ c<br/>Data Center(s)"]
    A1 <-->|"low-latency links"| A2
    A2 <-->|"low-latency links"| A3
```

**Design rules to remember**

| Concept | Scope |
|---|---|
| IAM | Global (not tied to one Region) |
| S3 bucket | Created in one Region, bucket names are globally unique |
| VPC | One Region, spans all AZs in that Region |
| Subnet | Exactly one AZ |
| EC2 instance | One AZ |
| EBS volume | One AZ |
| EBS snapshot | Region (stored in S3 internally) |
| AMI | Region |

### 1.2 Shared Responsibility Model

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph CUST["Customer: security IN the cloud"]
        C1["Data and encryption choices"]
        C2["IAM users, roles, policies"]
        C3["OS patching on EC2"]
        C4["Security groups, NACLs, firewall rules"]
        C5["Application code"]
    end
    subgraph AWSR["AWS: security OF the cloud"]
        A1["Physical data centers"]
        A2["Hardware, hypervisor (Nitro)"]
        A3["Global network"]
        A4["Managed service internals"]
    end
    CUST --- AWSR
```

For EC2 you manage the guest OS and everything above it. For managed services (such as RDS) AWS also patches the OS and database engine.

### 1.3 Ways to Interact with AWS

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    U["You"] --> C["Management Console<br/>(web UI)"]
    U --> CLI["AWS CLI"]
    U --> SDK["SDKs: boto3 (Python), Java, Go"]
    U --> IAC["Infrastructure as Code<br/>CloudFormation / Terraform"]
    C --> API["AWS API<br/>(every call is authenticated and authorized by IAM)"]
    CLI --> API
    SDK --> API
    IAC --> API
```

---

<a id="2-iam"></a>
## 2. IAM — Identity and Access Management

IAM answers two questions for every request: **Authentication** (who are you?) and **Authorization** (what are you allowed to do?). It is free and global.

### 2.1 Building Blocks

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    ROOT["Root user<br/>(account owner, use only for setup)"]
    ACC["AWS Account"]
    ROOT --- ACC
    ACC --> U["IAM User<br/>long-term credentials<br/>for a person or app"]
    ACC --> G["IAM Group<br/>collection of users"]
    ACC --> R["IAM Role<br/>temporary credentials<br/>assumed by anyone or anything"]
    ACC --> P["IAM Policy<br/>JSON permission document"]
    G -->|contains| U
    P -->|attached to| U
    P -->|attached to| G
    P -->|attached to| R
```

| Entity | Credentials | Typical use |
|---|---|---|
| Root user | Email plus password (enable MFA, then lock away) | Billing, closing the account, a few account-level tasks |
| IAM user | Password, access keys | Individual people (or legacy apps) |
| IAM group | None (just a container) | Give the same permissions to many users |
| IAM role | Temporary tokens from STS | EC2 instances, Lambda, cross-account access, federated users |
| Policy | Not an identity | Defines allow or deny |

### 2.2 Anatomy of a Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadBackupBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-backup-bucket",
        "arn:aws:s3:::my-backup-bucket/*"
      ],
      "Condition": {
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    }
  ]
}
```

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S["Statement"] --> E["Effect<br/>Allow or Deny"]
    S --> A["Action<br/>service:Operation"]
    S --> RS["Resource<br/>ARN(s) acted on"]
    S --> CO["Condition (optional)<br/>IP, MFA, time, tags"]
    S --> PR["Principal<br/>only in resource-based<br/>and trust policies"]
```

**ARN format:** `arn:partition:service:region:account-id:resource`

### 2.3 Policy Types

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    PT["IAM Policy Types"]
    PT --> ID["Identity-based<br/>attached to user, group, role"]
    PT --> RB["Resource-based<br/>attached to resource<br/>S3 bucket policy, KMS key policy"]
    PT --> PB["Permissions boundary<br/>maximum permissions<br/>an identity can ever get"]
    PT --> SCP["Service Control Policy (SCP)<br/>AWS Organizations guardrail<br/>on whole accounts"]
    PT --> SES["Session policy<br/>limits a temporary session"]
    ID --> ID1["AWS managed"]
    ID --> ID2["Customer managed"]
    ID --> ID3["Inline (embedded)"]
```

### 2.4 How AWS Evaluates a Request

Golden rule: **Explicit Deny always wins, then an explicit Allow is required, otherwise implicit Deny.**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    START["API request arrives"] --> D1{"Any explicit Deny<br/>in any applicable policy?"}
    D1 -->|Yes| DENY["DENY"]
    D1 -->|No| D2{"Blocked by SCP or<br/>permissions boundary?"}
    D2 -->|Yes| DENY
    D2 -->|No| D3{"Any explicit Allow<br/>(identity or resource policy)?"}
    D3 -->|Yes| ALLOW["ALLOW"]
    D3 -->|No| IMPL["Implicit DENY<br/>(default)"]
```

### 2.5 Roles and Temporary Credentials (STS)

A role has two parts: a **trust policy** (who may assume it) and **permission policies** (what it can do once assumed).

```mermaid
%%{init: {'theme':'neutral'}}%%
sequenceDiagram
    participant APP as App on EC2
    participant IMDS as Instance Metadata Service
    participant STS as AWS STS
    participant S3 as Amazon S3
    APP->>IMDS: Request role credentials (IMDSv2 token)
    IMDS->>STS: Assume role for the instance profile
    STS-->>IMDS: Temporary AccessKey, SecretKey, SessionToken
    IMDS-->>APP: Temporary credentials (auto-rotated)
    APP->>S3: PutObject signed with temporary credentials
    S3-->>APP: 200 OK (IAM authorizes the call)
```

Key point: **never put access keys inside an EC2 instance or code.** Attach a role via an **instance profile** instead.

### 2.6 Cross-Account Access

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph A["Account A (trusted)"]
        UA["User or role"]
    end
    subgraph B["Account B (owns resources)"]
        RB["Role with trust policy<br/>trusting Account A"]
        S3B[("S3 bucket")]
    end
    UA -->|"sts:AssumeRole"| RB
    RB -->|"permissions"| S3B
```

### 2.7 IAM Best Practices Checklist

- Enable **MFA** on root and every human user. Do not use root for daily work.
- Grant **least privilege**: start with nothing, add only what is needed.
- Use **roles**, not long-term access keys, for workloads.
- Use **groups** (or IAM Identity Center) to assign permissions to people.
- Rotate or delete unused credentials. Review with **IAM Access Analyzer** and credential reports.
- Use **conditions** (MFA required, source IP, tags) for sensitive actions.
- Log everything with **CloudTrail**.

---

<a id="3-vpc"></a>
## 3. VPC — Virtual Private Cloud

A VPC is a logically isolated network you define in a Region. You control IP ranges, subnets, routing and firewalls.

### 3.1 Anatomy of a VPC

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    INET(("Internet"))
    subgraph VPC["VPC 10.0.0.0/16 (Region)"]
        IGW["Internet Gateway"]
        subgraph AZA["Availability Zone a"]
            PUBA["Public subnet 10.0.1.0/24<br/>Web server, NAT Gateway"]
            PRVA["Private subnet 10.0.11.0/24<br/>App / Database server"]
        end
        subgraph AZB["Availability Zone b"]
            PUBB["Public subnet 10.0.2.0/24"]
            PRVB["Private subnet 10.0.12.0/24"]
        end
    end
    INET <--> IGW
    IGW <--> PUBA
    IGW <--> PUBB
    PUBA -->|"NAT Gateway"| IGW
    PRVA -.->|"outbound only via NAT"| PUBA
```

### 3.2 Core Components

| Component | Purpose | Key facts |
|---|---|---|
| **CIDR block** | IP range of the VPC | Between /16 (65,536 IPs) and /28 (16 IPs). Plan so ranges never overlap with on-premises or other VPCs. |
| **Subnet** | Slice of the VPC in **one AZ** | AWS reserves **5 IPs** per subnet (network, router, DNS, future, broadcast). |
| **Route table** | Rules deciding where traffic goes | Every subnet is associated with exactly one route table. |
| **Internet Gateway (IGW)** | Door between VPC and the internet | Horizontally scaled, highly available, no cost itself. |
| **NAT Gateway** | Lets private instances reach out (patches, APIs) without being reachable inbound | Lives in a **public** subnet, uses an Elastic IP, billed hourly plus data. |
| **Elastic IP** | Static public IPv4 | Remains yours until released. Billed when not attached or in use as public IPv4. |
| **ENI** | Virtual network card | Holds private IP, security groups, MAC. Can move between instances. |
| **Security Group** | Instance-level stateful firewall | Allow rules only. |
| **Network ACL** | Subnet-level stateless firewall | Allow and deny rules, numbered, evaluated in order. |
| **VPC Endpoint** | Private path to AWS services | Gateway type (S3, DynamoDB) or Interface type (PrivateLink). |
| **Peering / Transit Gateway** | Connect VPCs | Peering is non-transitive. Transit Gateway is a hub. |
| **VPN / Direct Connect** | Connect to on-premises | VPN over internet, Direct Connect dedicated fiber. |
| **Flow Logs** | Record IP traffic metadata | Troubleshooting and audit. |

### 3.3 Public vs Private Subnet

A subnet is **public** only because its route table has a route to an **Internet Gateway** and its instances have public IPs.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph PUB["Public subnet route table"]
        R1["10.0.0.0/16 -> local"]
        R2["0.0.0.0/0 -> Internet Gateway"]
    end
    subgraph PRV["Private subnet route table"]
        R3["10.0.0.0/16 -> local"]
        R4["0.0.0.0/0 -> NAT Gateway"]
    end
```

### 3.4 Traffic Flow

```mermaid
%%{init: {'theme':'neutral'}}%%
sequenceDiagram
    participant U as User on Internet
    participant IGW as Internet Gateway
    participant WEB as Web EC2 (public subnet)
    participant DB as DB EC2 (private subnet)
    participant NAT as NAT Gateway
    U->>IGW: HTTPS request
    IGW->>WEB: Forward (NACL, then Security Group checks)
    WEB->>DB: Query on port 1521 / 5432 (private IP, local route)
    DB-->>WEB: Result
    WEB-->>U: Response
    DB->>NAT: Outbound patch download
    NAT->>IGW: Translated to NAT public IP
```

### 3.5 Security Group vs Network ACL

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    NET(("Traffic")) --> NACL["Network ACL<br/>subnet boundary<br/>stateless<br/>allow and deny"]
    NACL --> SG["Security Group<br/>instance (ENI) boundary<br/>stateful<br/>allow only"]
    SG --> INST["EC2 instance"]
```

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Instance / ENI | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow return traffic explicitly) |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules together | Lowest rule number first |
| Default | Deny all inbound, allow all outbound | Default NACL allows all |
| Reference other SGs | Yes (for example allow from `sg-web`) | No (CIDR only) |

**Security group chaining example:** the DB security group allows port 1521 only from the app server's security group, not from an IP range.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    I(("Internet")) -->|"443"| SGW["SG-Web"]
    SGW -->|"8080"| SGA["SG-App<br/>source = SG-Web"]
    SGA -->|"1521"| SGD["SG-DB<br/>source = SG-App"]
```

### 3.6 Private Access to AWS Services (VPC Endpoints)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph VPC["VPC"]
        EC2["EC2 in private subnet"]
        GE["Gateway Endpoint<br/>(route table entry)"]
    end
    EC2 --> GE
    GE -->|"stays on AWS network"| S3[("Amazon S3")]
    EC2 -. "without endpoint: via NAT + internet" .-> S3
```

### 3.7 Connectivity Options

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    VPCA["VPC A"]
    VPCB["VPC B"]
    VPCC["VPC C"]
    TGW["Transit Gateway<br/>(hub)"]
    OP["On-premises data center"]
    VPCA <-->|"VPC Peering<br/>(1-to-1, non-transitive)"| VPCB
    VPCA --- TGW
    VPCB --- TGW
    VPCC --- TGW
    TGW ---|"Site-to-Site VPN"| OP
    TGW ---|"Direct Connect"| OP
```

### 3.8 Typical Three-Tier Design

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    USER(("Users")) --> ALB["Application Load Balancer<br/>public subnets (2 AZs)"]
    ALB --> APP1["App EC2 - AZ a<br/>private subnet"]
    ALB --> APP2["App EC2 - AZ b<br/>private subnet"]
    APP1 --> DBP[("Primary DB<br/>private DB subnet - AZ a")]
    APP2 --> DBP
    DBP -->|"replication"| DBS[("Standby DB<br/>private DB subnet - AZ b")]
    APP1 -.-> NAT["NAT Gateway"]
    APP2 -.-> NAT
```

---

<a id="4-ec2"></a>
## 4. EC2 — Elastic Compute Cloud

EC2 provides resizable virtual servers (hardware as a service). You pick the OS image, CPU/RAM size, storage, network and security, and pay for what you use.

### 4.1 What Makes Up an Instance

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    ROOT["EC2 Instance"]
    ROOT --> AMI["AMI"]
    ROOT --> TYP["Instance type"]
    ROOT --> STO["Storage"]
    ROOT --> NET["Networking"]
    ROOT --> ACC["Access"]
    ROOT --> CFG["Configuration"]
    AMI --> A1["OS plus software template"]
    TYP --> T1["vCPU"]
    TYP --> T2["Memory"]
    TYP --> T3["Network speed"]
    STO --> S1["EBS volumes"]
    STO --> S2["Instance store"]
    NET --> N1["Subnet in one AZ"]
    NET --> N2["ENI and private IP"]
    NET --> N3["Public or Elastic IP"]
    NET --> N4["Security groups"]
    ACC --> C1["Key pair for SSH or RDP"]
    ACC --> C2["IAM role via instance profile"]
    CFG --> G1["User data bootstrap script"]
    CFG --> G2["Tags"]
    CFG --> G3["Placement group"]
```

### 4.2 AMI to Instances (1 to many)

An **AMI** (Amazon Machine Image) holds the root volume snapshot, launch permissions and block device mapping. One AMI can launch many instances.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SRC["Sources of AMI<br/>AWS-provided, Marketplace,<br/>Community, your own"] --> AMI["AMI"]
    AMI --> I1["Instance 1"]
    AMI --> I2["Instance 2"]
    AMI --> I3["Instance N"]
    I1 -->|"create image"| AMI2["Your custom AMI<br/>(golden image)"]
```

AMIs are Region-specific. Copy an AMI to use it in another Region.

### 4.3 Launch Sequence

```mermaid
%%{init: {'theme':'neutral'}}%%
sequenceDiagram
    participant U as You
    participant API as EC2 API
    participant S3 as S3 / EBS snapshot
    participant H as Host (Nitro)
    U->>API: RunInstances (AMI, type, subnet, SG, key pair, role)
    API->>S3: Locate AMI snapshot
    S3-->>H: Build root EBS volume
    API->>H: Place instance on capacity in the AZ
    H-->>U: State pending, then running
    U->>H: Attach extra EBS volume, assign Elastic IP
    H->>H: Run user data script on first boot
```

### 4.4 Instance Lifecycle

```mermaid
%%{init: {'theme':'neutral'}}%%
stateDiagram-v2
    [*] --> pending
    pending --> running
    running --> stopping: Stop
    stopping --> stopped
    stopped --> pending: Start
    running --> shutting_down: Terminate
    stopped --> shutting_down: Terminate
    shutting_down --> terminated
    running --> running: Reboot
    running --> stopping: Hibernate
    terminated --> [*]
```

| Action | Compute billing | EBS data | Public IP | Instance store data |
|---|---|---|---|---|
| Running | Yes | Kept | Kept | Kept |
| **Stop** | **No** (EBS still billed) | Kept | **Changes** (unless Elastic IP) | **Lost** |
| **Hibernate** | No (EBS billed) | Kept, RAM saved to EBS | Changes | Lost |
| **Reboot** | Yes | Kept | Kept | Kept |
| **Terminate** | No | Root deleted by default (`DeleteOnTermination`), others kept by default | Released | Lost |

Enable **termination protection** on critical servers.

### 4.5 Instance Types and Naming

Name format: **family + generation + attributes . size**, for example `m5d.xlarge` or `r6i.2xlarge`.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    T["EC2 Instance Families"]
    T --> GP["General Purpose<br/>M, T<br/>balanced web and app servers"]
    T --> CO["Compute Optimized<br/>C<br/>batch, gaming, encoding"]
    T --> ME["Memory Optimized<br/>R, X, z<br/>databases, in-memory caches, Oracle"]
    T --> ST["Storage Optimized<br/>I, D, H<br/>high IOPS, data warehouses"]
    T --> AC["Accelerated Computing<br/>P, G, Inf, Trn<br/>GPU, ML"]
```

- **T family** is burstable (CPU credits) and good for dev/test.
- **Size ladder:** nano, micro, small, medium, large, xlarge, 2xlarge ... Each step up roughly doubles vCPU and memory.
- Compare instances by: hourly price, reserved price, memory, vCPUs, storage, network.

### 4.6 Purchasing Options

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    P["EC2 Purchasing Options"]
    P --> OD["On-Demand<br/>pay per second, no commitment<br/>unpredictable or short workloads"]
    P --> RI["Reserved Instances / Savings Plans<br/>1 or 3 year commitment<br/>large discount, steady-state workloads"]
    P --> SP["Spot Instances<br/>spare capacity, up to ~90% cheaper<br/>can be reclaimed with 2-minute notice<br/>fault-tolerant batch jobs"]
    P --> DH["Dedicated Hosts / Instances<br/>physical server for you<br/>licensing (BYOL) and compliance"]
    P --> CR["Capacity Reservations<br/>guarantee capacity in an AZ"]
```

**Oracle note:** per-core or per-socket licensing often pushes teams toward Dedicated Hosts or License Included models, so check Oracle's cloud licensing policy.

### 4.7 Storage Attached to EC2

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    EC2["EC2 Instance"]
    EC2 --> EBS["EBS volumes<br/>network-attached, persistent,<br/>snapshot to S3"]
    EC2 --> IS["Instance Store<br/>physically attached NVMe/SSD<br/>very fast but EPHEMERAL"]
    EC2 --> EFS["EFS<br/>shared network file system (NFS)<br/>many instances at once"]
    EC2 -.-> S3["S3<br/>via API/SDK, not a mounted disk"]
```

### 4.8 Bootstrapping, Metadata and Access

- **User data**: script run once at first launch (install packages, configure).
- **Instance Metadata Service (IMDS)** at `http://169.254.169.254/` gives the instance its own info and role credentials. Use **IMDSv2** (token-based) for protection against SSRF.
- **Key pair**: public key stored on instance, you keep the private key (`.pem`) for SSH (Linux) or to decrypt the Windows password.
- **Systems Manager Session Manager** gives shell access with no open port 22 and no key pair.

### 4.9 Scaling and High Availability

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    USERS(("Users")) --> ELB["Elastic Load Balancer"]
    ELB --> E1["EC2 - AZ a"]
    ELB --> E2["EC2 - AZ b"]
    ELB --> E3["EC2 - AZ c"]
    subgraph ASG["Auto Scaling Group (min / desired / max)"]
        E1
        E2
        E3
    end
    CW["CloudWatch metrics<br/>CPU, requests"] -->|"scale out / in policy"| ASG
```

- **Vertical scaling**: change to a bigger instance type (requires stop and start).
- **Horizontal scaling**: add or remove instances (Auto Scaling Group plus load balancer).

### 4.10 Placement Groups

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    PG["Placement Groups"]
    PG --> CL["Cluster<br/>same rack/AZ, lowest latency<br/>HPC"]
    PG --> SPR["Spread<br/>each instance on different hardware<br/>max 7 per AZ, critical small sets"]
    PG --> PAR["Partition<br/>groups on separate racks<br/>Hadoop, Kafka, Cassandra"]
```

---

<a id="5-ebs"></a>
## 5. EBS — Elastic Block Store

EBS provides persistent **block storage** volumes for EC2. A volume lives in **one AZ**, is replicated within that AZ, and behaves like a raw disk you format with a file system.

### 5.1 Relationship with EC2

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph AZ["Availability Zone a"]
        EC2["EC2 Instance"]
        ROOT[("Root volume<br/>/dev/xvda")]
        DATA1[("Data volume<br/>/dev/sdf")]
        DATA2[("Data volume<br/>/dev/sdg")]
        EC2 --- ROOT
        EC2 --- DATA1
        EC2 --- DATA2
    end
    DATA1 -->|"snapshot"| SNAP[("Snapshot<br/>stored durably in S3, Region-wide")]
```

- One volume attaches to **one instance at a time** (exception: **io1/io2 Multi-Attach** on Nitro instances in the same AZ).
- One instance can have **many** volumes.
- A volume must be in the **same AZ** as the instance.
- Volumes persist independent of the instance (you can detach and attach elsewhere).

### 5.2 Volume Types

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    V["EBS Volume Types"]
    V --> SSD["SSD-backed<br/>(IOPS-driven)"]
    V --> HDD["HDD-backed<br/>(throughput-driven)"]
    SSD --> GP3["gp3 - General Purpose<br/>baseline 3,000 IOPS / 125 MiB/s<br/>tunable up to 16,000 IOPS"]
    SSD --> GP2["gp2 - General Purpose (older)<br/>IOPS tied to size, 3 per GiB"]
    SSD --> IO2["io2 / io2 Block Express<br/>Provisioned IOPS<br/>highest durability and performance<br/>critical databases like Oracle"]
    SSD --> IO1["io1 - Provisioned IOPS"]
    HDD --> ST1["st1 - Throughput Optimized<br/>big data, logs, streaming"]
    HDD --> SC1["sc1 - Cold HDD<br/>lowest cost, infrequent access"]
```

| Type | Medium | Best for | Can be boot volume |
|---|---|---|---|
| gp3 | SSD | Default for most workloads, dev/test, boot | Yes |
| gp2 | SSD | Legacy general purpose | Yes |
| io2 / io1 | SSD | Latency-sensitive, IOPS-heavy databases | Yes |
| st1 | HDD | Large sequential reads (data warehouse, logs) | No |
| sc1 | HDD | Cold, rarely accessed data | No |

Volume size range is about 1 GiB up to 16 TiB for most types. Check current limits in the AWS docs.

### 5.3 Snapshots

A snapshot is a **point-in-time backup** stored in S3 (managed by AWS). The first is full, later ones are **incremental** (only changed blocks), yet each snapshot can restore a full volume.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    V[("EBS Volume")] -->|"Snapshot 1 (full)"| S1[("Snap 1")]
    V -->|"Snapshot 2 (changed blocks only)"| S2[("Snap 2")]
    V -->|"Snapshot 3 (changed blocks only)"| S3x[("Snap 3")]
    S3x -->|"restore"| NV[("New volume")]
```

**Moving data across AZ or Region**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    VA[("Volume in AZ a")] -->|"1. Create snapshot"| SN[("Snapshot")]
    SN -->|"2. Create volume in AZ b"| VB[("Volume in AZ b")]
    SN -->|"2b. Copy snapshot to other Region"| SN2[("Snapshot in Region 2")]
    SN2 --> VC[("Volume in Region 2")]
```

Automate with **Amazon Data Lifecycle Manager** or AWS Backup.

### 5.4 Encryption

- Encrypt with **AWS KMS** keys (AES-256). Encryption covers data at rest, data in transit between instance and volume, snapshots and volumes created from them.
- Can enable **encryption by default** per Region.
- Overhead is minimal, so encrypt everything.

### 5.5 EBS vs Instance Store

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph EB["EBS"]
        E1["Persistent"]
        E2["Survives stop or terminate*"]
        E3["Snapshot support"]
        E4["Resizable and changeable type live"]
    end
    subgraph IS["Instance Store"]
        I1["Ephemeral"]
        I2["Lost on stop, terminate or failure"]
        I3["Highest local I/O, no extra cost"]
        I4["Use for cache, scratch, temp data"]
    end
```

\* Root volume is deleted on terminate by default unless `DeleteOnTermination` is turned off.

### 5.6 Performance and Tuning Concepts

- **IOPS**: operations per second (small random I/O, databases).
- **Throughput**: MiB/s (large sequential I/O).
- **Latency**: time per operation.
- Use **EBS-optimized** instances for dedicated bandwidth between instance and EBS.
- **Elastic Volumes**: change size, type and IOPS while attached, no downtime (then extend the file system).
- Databases: separate volumes for data files, redo/WAL logs and backups; striping (RAID 0) several volumes can raise performance.

---

<a id="6-s3"></a>
## 6. S3 — Simple Storage Service

S3 is **object storage**: store any amount of data as objects in buckets, accessed via HTTPS API. It is Regional, highly durable (designed for 99.999999999 percent, "11 nines") and effectively unlimited.

### 6.1 Data Model

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    ACC["AWS Account"] --> B["Bucket<br/>globally unique name, lives in one Region"]
    B --> O1["Object<br/>key: logs/2026/10/app.log"]
    B --> O2["Object<br/>key: backups/oracle/full.dmp"]
    O1 --> OD["Object parts"]
    OD --> K["Key (name / path)"]
    OD --> VAL["Value (data, up to 5 TB)"]
    OD --> MD["Metadata"]
    OD --> VID["Version ID (if versioning on)"]
    OD --> TG["Tags"]
```

- S3 has a **flat** namespace. Slashes in keys only look like folders (prefixes).
- A single PUT can upload up to 5 GB. Use **multipart upload** for large files (recommended above ~100 MB, required above 5 GB). Max object size is 5 TB.
- Since December 2020 S3 provides **strong read-after-write consistency** for all operations.

### 6.2 Storage Classes

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    A["S3 Standard<br/>frequent access, ms latency"] --> B["S3 Intelligent-Tiering<br/>unknown or changing patterns,<br/>auto-moves between tiers"]
    B --> C["S3 Standard-IA<br/>infrequent access, 3+ AZs"]
    C --> D["S3 One Zone-IA<br/>infrequent, single AZ, cheaper"]
    D --> E["S3 Glacier Instant Retrieval<br/>archive, ms retrieval"]
    E --> F["S3 Glacier Flexible Retrieval<br/>archive, minutes to hours"]
    F --> G["S3 Glacier Deep Archive<br/>cheapest, retrieval in hours (about 12 or more)"]
```

Rule of thumb: going down the ladder lowers **storage cost** and raises **retrieval cost / time** (and minimum storage duration charges apply on IA and Glacier classes).

### 6.3 Lifecycle Rules

Automate transitions and deletion by age.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    D0["Day 0<br/>Standard"] -->|"30 days"| D30["Standard-IA"]
    D30 -->|"90 days"| D90["Glacier Flexible Retrieval"]
    D90 -->|"365 days"| D365["Deep Archive"]
    D365 -->|"7 years"| DEL["Expire (delete)"]
```

### 6.4 Versioning, Delete Markers and MFA Delete

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    subgraph NV["Versioning OFF"]
        N1["PUT file.txt"] --> N2["PUT file.txt again<br/>(overwrites, old data lost)"]
    end
    subgraph WV["Versioning ON"]
        W1["PUT file.txt -> v1"] --> W2["PUT file.txt -> v2<br/>(v1 kept)"]
        W2 --> W3["DELETE file.txt -> delete marker<br/>(v1 and v2 recoverable)"]
    end
```

Versioning protects against accidental overwrite and delete. Once enabled it can only be **suspended**, not turned off.

### 6.5 Access Control

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    REQ["Request to S3 object"] --> BPA{"Block Public Access<br/>allows this?"}
    BPA -->|"No"| DENY["DENY"]
    BPA -->|"Yes"| EXD{"Explicit Deny<br/>in IAM, bucket policy, SCP?"}
    EXD -->|"Yes"| DENY
    EXD -->|"No"| ALW{"Allow in IAM policy<br/>or bucket policy<br/>(same account) ?"}
    ALW -->|"Yes"| OK["ALLOW"]
    ALW -->|"No"| DENY
```

| Mechanism | Use |
|---|---|
| **IAM policy** | Control what your users and roles can do on buckets |
| **Bucket policy** | Resource-based JSON on the bucket; grant cross-account or public (rare) access, enforce TLS, restrict by VPC endpoint |
| **Block Public Access** | Account and bucket-level safety switch (on by default for new buckets) |
| **ACLs** | Legacy; disabled by default for new buckets (Object Ownership: bucket owner enforced) |
| **Presigned URL** | Temporary link to upload or download one object without AWS credentials |
| **Access Points** | Named endpoints with their own policies for shared datasets |

Example bucket policy forcing HTTPS:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
    "Condition": { "Bool": { "aws:SecureTransport": "false" } }
  }]
}
```

### 6.6 Presigned URL Flow

```mermaid
%%{init: {'theme':'neutral'}}%%
sequenceDiagram
    participant C as Client (browser)
    participant APP as Your app (has IAM role)
    participant S3 as Amazon S3
    C->>APP: Request to download report.pdf
    APP->>S3: Generate presigned URL (valid 15 minutes)
    APP-->>C: Return URL
    C->>S3: GET using presigned URL
    S3-->>C: Object data (until URL expires)
```

### 6.7 Encryption

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    ENC["S3 Encryption"]
    ENC --> TR["In transit<br/>HTTPS / TLS"]
    ENC --> AR["At rest (server-side)"]
    ENC --> CS["Client-side<br/>encrypt before upload"]
    AR --> S1["SSE-S3<br/>AWS-managed keys (default for all new objects)"]
    AR --> S2["SSE-KMS<br/>KMS keys, audit trail, key control"]
    AR --> S3C["SSE-C<br/>customer-provided keys"]
```

### 6.7a Replication

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    SB[("Source bucket<br/>Region A")] -->|"CRR: Cross-Region Replication"| DB1[("Destination bucket<br/>Region B")]
    SB -->|"SRR: Same-Region Replication"| DB2[("Destination bucket<br/>Region A")]
```

Both source and destination need **versioning enabled**. Replication applies to new objects after the rule is created (use Batch Replication for existing ones).

### 6.8 Event Notifications and Integrations

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    UP["Object uploaded<br/>(s3:ObjectCreated)"] --> S3[("S3 bucket")]
    S3 --> L["AWS Lambda<br/>process or transform"]
    S3 --> Q["SQS queue<br/>buffer work"]
    S3 --> N["SNS topic<br/>fan-out alerts"]
    S3 --> EB["EventBridge<br/>rules and routing"]
```

### 6.9 Other Useful S3 Features

| Feature | What it does |
|---|---|
| Static website hosting | Serve HTML/JS directly from a bucket (put CloudFront in front for HTTPS and caching) |
| Transfer Acceleration | Faster uploads from far away via edge locations |
| Object Lock (WORM) | Prevent deletion or change for a retention period (compliance) |
| S3 Select / Athena | Query data in place with SQL |
| Inventory and Storage Lens | Reports and analytics on your storage |
| Requester Pays | Downloader pays the transfer cost |

---

<a id="7-putting-it-all-together"></a>
## 7. Putting It All Together

### 7.1 One Picture of All Five Services

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    USER(("User")) --> IGW["Internet Gateway"]
    subgraph IAMBOX["IAM governs every API call"]
        direction TB
        subgraph VPC["VPC 10.0.0.0/16"]
            direction TB
            subgraph PUB["Public subnet"]
                ALB["Load Balancer"]
            end
            subgraph PRV["Private subnet (AZ a)"]
                EC2["EC2 Instance<br/>SG: allow from ALB only<br/>Instance profile (IAM role)"]
                EBS[("EBS volumes<br/>OS + data")]
            end
            VPCE["S3 Gateway Endpoint"]
        end
    end
    IGW --> ALB --> EC2
    EC2 --- EBS
    EC2 --> VPCE --> S3[("S3 bucket<br/>backups, logs, static files")]
    EBS -->|"snapshots"| S3
```

### 7.2 Worked Example: Oracle Database on EC2

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph VPC["VPC"]
        direction TB
        APP["App servers<br/>private subnet"] -->|"SG allows 1521 from app SG"| ORA["Oracle DB on EC2<br/>memory-optimized (r-family)<br/>private DB subnet"]
        ORA --- D1[("EBS io2<br/>datafiles")]
        ORA --- D2[("EBS gp3<br/>redo and archive logs")]
    end
    ORA -->|"RMAN backup via IAM role"| S3[("S3 backup bucket<br/>lifecycle to Glacier")]
    D1 -->|"EBS snapshots"| SNAP[("Snapshots")]
    ORA -->|"Data Guard"| STBY["Standby Oracle<br/>EC2 in AZ b"]
```

| Layer | Decision |
|---|---|
| IAM | Role on the instance allowing only `s3:PutObject` / `GetObject` on the backup bucket |
| VPC | DB in private subnet, no public IP, SG source-limited to app SG, admin via Session Manager or VPN |
| EC2 | Memory-optimized instance, Dedicated Host if licensing requires, Reserved/Savings Plan for steady use |
| EBS | io2 for datafiles, gp3 for logs, encrypted with KMS, snapshots via Data Lifecycle Manager |
| S3 | RMAN backups, versioning on, lifecycle to Glacier, Object Lock if compliance demands |

### 7.3 Request Lifecycle: Upload File from App to S3

```mermaid
%%{init: {'theme':'neutral'}}%%
sequenceDiagram
    participant APP as App on EC2 (private subnet)
    participant IAM as IAM and STS
    participant VPCE as S3 Gateway Endpoint
    participant S3 as S3 Bucket
    APP->>IAM: Get temporary credentials from instance role
    IAM-->>APP: Credentials
    APP->>VPCE: PutObject (signed request)
    VPCE->>S3: Forward over AWS network
    S3->>IAM: Check identity policy, bucket policy, Block Public Access
    IAM-->>S3: Allowed
    S3-->>APP: 200 OK, object stored (encrypted at rest)
```

---

<a id="8-comparison-tables-and-cheat-sheet"></a>
## 8. Comparison Tables and Cheat Sheet

### 8.1 Storage Choices

| | EBS | Instance Store | EFS | S3 |
|---|---|---|---|---|
| Type | Block | Block | File (NFS) | Object |
| Persistence | Persistent | Ephemeral | Persistent | Persistent |
| Scope | One AZ | One host | Region (multi-AZ) | Region |
| Attach to | One instance (Multi-Attach for io) | One instance | Thousands of instances | Anyone via API |
| Access | Mounted disk | Mounted disk | Mounted share | HTTPS API |
| Typical use | OS, databases | Cache, temp | Shared content | Backups, data lake, static files |

### 8.2 Scope Cheat Sheet

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    GL["Global"] --> IAMG["IAM, Route 53, CloudFront"]
    RG["Regional"] --> RGL["VPC, S3 bucket, AMI, EBS snapshot, Lambda"]
    AZS["Single AZ"] --> AZL["Subnet, EC2 instance, EBS volume"]
```

### 8.3 Frequently Confused Pairs

| Pair | Difference |
|---|---|
| Security Group vs NACL | Instance, stateful, allow-only vs subnet, stateless, allow and deny |
| IAM user vs role | Long-term credentials for one identity vs temporary credentials assumable by many |
| Identity policy vs resource policy | Attached to who is calling vs attached to what is called (has Principal) |
| Stop vs Terminate | Instance can restart and EBS persists vs instance is deleted |
| Internet Gateway vs NAT Gateway | Two-way internet access for public subnets vs outbound-only for private subnets |
| EBS snapshot vs AMI | Backup of a volume vs bootable template (includes snapshots plus metadata) |
| S3 bucket policy vs ACL | Modern JSON resource policy vs legacy per-object grants |
| Elastic IP vs public IP | Static, yours until released vs dynamic, lost on stop |
| Vertical vs horizontal scaling | Bigger instance vs more instances |

### 8.4 Pricing Levers

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    ROOT["AWS Cost Drivers"]
    ROOT --> EC2["EC2"]
    ROOT --> EBS["EBS"]
    ROOT --> S3["S3"]
    ROOT --> VPC["VPC"]
    ROOT --> IAM["IAM"]
    EC2 --> E1["Instance type and hours"]
    EC2 --> E2["Purchasing option"]
    EC2 --> E3["Data transfer out"]
    EBS --> B1["GB provisioned per month"]
    EBS --> B2["Provisioned IOPS and throughput"]
    EBS --> B3["Snapshot storage"]
    S3 --> S1["GB stored per class"]
    S3 --> S2["Requests PUT / GET"]
    S3 --> S4["Retrieval and transfer out"]
    VPC --> V1["NAT Gateway hours and data"]
    VPC --> V2["Public IPv4 addresses"]
    VPC --> V3["VPN and Transit Gateway"]
    IAM --> I1["Free"]
```

Cost tips: right-size instances, delete unattached EBS volumes and old snapshots, use gp3 over gp2, use S3 lifecycle and Intelligent-Tiering, use VPC endpoints to avoid NAT data charges, and stop non-production instances after hours.

### 8.5 Security Layers (Defense in Depth)

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    L1["1. IAM: who may call APIs (MFA, least privilege, roles)"]
    L2["2. VPC: network isolation (private subnets, NACLs)"]
    L3["3. Security Groups: instance firewall"]
    L4["4. OS and application hardening and patching"]
    L5["5. Encryption: EBS and S3 at rest, TLS in transit, KMS"]
    L6["6. Monitoring: CloudTrail, CloudWatch, VPC Flow Logs, GuardDuty"]
    L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

---

<a id="9-hands-on-labs"></a>
## 9. Hands-on Labs

Use the AWS Free Tier, set a **billing alarm** first, and clean up after each lab.

| Lab | Steps | Concepts practiced |
|---|---|---|
| 1. Secure the account | Enable MFA on root. Create an admin IAM user (or IAM Identity Center user) and a group with a policy. Log in as that user. | IAM users, groups, policies, MFA |
| 2. Build a VPC | Create VPC `10.0.0.0/16`, two public and two private subnets across 2 AZs, IGW, public route table, NAT Gateway for private route table. | VPC, subnets, routes, IGW, NAT |
| 3. Launch EC2 | Launch a `t3.micro` Amazon Linux instance in a public subnet with a security group allowing SSH from your IP. Connect. Install a web server with user data. | EC2, AMI, SG, key pair, user data |
| 4. Add and snapshot EBS | Create a 5 GiB gp3 volume, attach, format, mount, write a file. Snapshot it. Create a new volume from the snapshot in another AZ. | EBS, snapshots, AZ scope |
| 5. EC2 role to S3 | Create a bucket. Create a role with S3 access to that bucket only, attach as instance profile. Use `aws s3 cp` from the instance with no access keys. | IAM roles, S3, instance profile |
| 6. S3 features | Enable versioning, upload and overwrite a file, delete it and recover it. Add a lifecycle rule. Generate a presigned URL. | Versioning, lifecycle, presigned URL |
| 7. Private S3 access | Add an S3 Gateway Endpoint, move the instance to a private subnet, confirm S3 access still works and without NAT. | VPC endpoints |
| 8. Cleanup | Terminate instances, delete volumes, snapshots, NAT Gateway, Elastic IPs, buckets. | Cost control |

Sample CLI commands:

```bash
# IAM
aws iam create-group --group-name Admins
aws iam attach-group-policy --group-name Admins --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# EC2 and EBS
aws ec2 run-instances --image-id <ami-id> --instance-type t3.micro --subnet-id <subnet-id> --key-name my-key
aws ec2 create-volume --size 5 --volume-type gp3 --availability-zone ap-south-1a
aws ec2 attach-volume --volume-id <vol-id> --instance-id <i-id> --device /dev/sdf
aws ec2 create-snapshot --volume-id <vol-id> --description "lab snapshot"

# S3
aws s3 mb s3://my-unique-bucket-name
aws s3 cp backup.dmp s3://my-unique-bucket-name/backups/
aws s3 presign s3://my-unique-bucket-name/backups/backup.dmp --expires-in 900
```

Python (boto3) equivalent for S3 upload:

```python
import boto3

s3 = boto3.client("s3")   # picks up the EC2 instance role automatically
s3.upload_file("backup.dmp", "my-unique-bucket-name", "backups/backup.dmp")
```

---

<a id="10-self-check-questions"></a>
## 10. Self-Check Questions

1. What is the difference between a Region and an Availability Zone, and which resources are bound to a single AZ?
2. In what order does IAM evaluate Deny, Allow and the default? What happens if two policies disagree?
3. Why should an EC2 application use an IAM role rather than access keys? How does it receive credentials?
4. What makes a subnet "public"? Where must a NAT Gateway be placed?
5. Security group vs NACL: which is stateful, and which supports deny rules?
6. What happens to the public IP, EBS data and instance store data when you stop an instance? When you terminate it?
7. Which EBS volume types can be boot volumes? Which is best for a latency-sensitive Oracle datafile?
8. How do you move an EBS volume to another AZ or Region?
9. Why is S3 not a mounted disk, and what is its consistency model?
10. Name three S3 features that protect against accidental deletion or tampering.
11. Design a private-subnet database that can back up to S3 without internet access. Which components do you need?
12. How would you reduce the monthly bill of a steady-state production EC2 fleet with infrequently accessed backups?

---

### Suggested Next Topics

RDS and Aurora, Route 53, ELB and Auto Scaling in depth, CloudWatch and CloudTrail, KMS, Lambda, CloudFormation / Terraform, AWS DMS and Schema Conversion Tool, Databricks on AWS.

*Notes: AWS limits, prices and defaults change over time. Verify specifics (IOPS maximums, volume sizes, storage class minimum durations, public IPv4 pricing) in the current AWS documentation.*
