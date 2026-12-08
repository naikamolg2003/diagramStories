# Data Architect Interview Prep (Quick Start)

Target: Senior Data Migration & Modernization Architect | Data / Cloud Data Architect

## 1. What interviewers test

```
+----------------+     +-----------------+     +------------------+
|  Fundamentals  | --> |  Design & Trade | --> |  Leadership &    |
|  (models, SQL, |     |  offs (cloud,   |     |  Communication   |
|  DB internals) |     |  cost, security)|     |  (stakeholders)  |
+----------------+     +-----------------+     +------------------+
```

Most senior rounds weigh the middle and right boxes more than the left.

## 2. Core topics checklist

| Area | Be ready to explain |
|---|---|
| Modeling | 3NF vs dimensional (star schema), SCD types, keys, partitioning |
| Migration | Assess, strategy (rehost / replatform / refactor), cutover, validation, rollback |
| Cloud data | OCI and one more cloud (AWS/Azure): storage, networking, IAM, managed databases |
| Lakehouse | Delta tables, bronze / silver / gold, batch vs streaming, Unity Catalog basics |
| Performance | Execution plans, indexing, statistics, partitioning, bottleneck analysis |
| Governance | GDPR, retention and archival, data lineage, access control, encryption |
| Resilience | HA vs DR, RPO and RTO, backup strategy |
| Cost | Compute and storage separation, right-sizing, cost estimate for a migration |

## 3. Design question framework (use for any "design X" question)

```
1. Clarify  -->  2. Requirements  -->  3. Options  -->  4. Decide  -->  5. Risks
 (users,         (volume, latency,      (2-3 designs,    (justify with    (failure modes,
  scope)          compliance, budget)    pros and cons)   trade-offs)      cost, rollback)
```

Always state trade-offs out loud. Interviewers score your reasoning, not a single right answer.

## 4. Practice questions

**Migration**
1. Walk me through how you would migrate a 5 TB Oracle database to the cloud with minimal downtime.
2. How do you validate that source and target data match?
3. How do you decide between rehost, replatform and refactor?

**Design**
4. Design a data platform for a bank that needs reporting, archival and GDPR compliance.
5. When would you choose a lakehouse over a traditional warehouse?
6. How would you design for 99.9% availability and a 1-hour RTO?

**Modeling and performance**
7. A report that took 5 minutes now takes 40. How do you investigate?
8. Normalized or dimensional: how do you choose?

**Behavioral**
9. Tell me about a migration that went wrong and what you changed afterwards.
10. How do you handle a stakeholder who disagrees with your design?

## 5. Your story bank (prepare one STAR answer for each)

Use Situation, Task, Action, Result. Add real numbers.

| Project | Prepare to say |
|---|---|
| MSSQL to Oracle migration (on-prem / cloud) | Scope, strategy chosen and why, issues found, outcome: [volume], [downtime] |
| OLAP restructure | Problem, new model, result: [before / after performance] |
| GDPR archival | Requirements, design, how compliance was proven |
| Legacy code analysis (PowerBuilder, PL/SQL) | How you reverse-engineered it and what you recommended |

## 6. Self-introduction (60 seconds)

> I am a data migration and modernization architect with 22 years in enterprise databases. I have led MSSQL-to-Oracle migrations on-premises and on cloud, restructured an OLAP system and delivered a GDPR archival programme. I am OCI Migration Architect and Databricks Data Engineer certified. I help organizations move legacy systems to the cloud and redesign them for performance, governance and scale.

## 7. Gap plan (be honest in interviews)

- Hands-on lab: OCI (VCN, database, IAM), then AWS (S3, RDS, DMS)
- Databricks: bronze / silver / gold pipeline on the free edition
- Capstone: migrate a sample schema, compare before / after, document decisions and cost
- Say "I have built this in a lab and led it in production on Oracle" rather than overstating

## 8. Final-week checklist

- [ ] Three STAR stories with numbers
- [ ] Two full design walkthroughs rehearsed aloud
- [ ] Questions to ask them: team structure, data volumes, cloud strategy, how success is measured
- [ ] Salary range and band confirmed with the recruiter before final rounds
