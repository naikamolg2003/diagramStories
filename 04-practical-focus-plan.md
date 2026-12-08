# Practical Focus Plan: What to Do, in Order

Goal: be able to say "I have built this" for the skills that matter, while the job search runs in parallel.
Time budget: about 10 to 15 hours a week for 6 weeks. Adjust, but keep the order.

## 1. Priorities at a glance

| Priority | Focus | Why it matters | Time |
|---|---|---|---|
| 1 | Capstone: legacy database to cloud and lakehouse | One project that proves migration, modeling and modern data together | 3 to 4 weeks |
| 2 | Oracle to PostgreSQL conversion lab | Directly uses your Oracle depth and is a common modernization ask | 1 week |
| 3 | Databricks medallion pipeline | Backs up your certification with something you built | 1 to 2 weeks |
| 4 | OCI hands-on (network, database, IAM, migration) | Backs up your OCI certification | 1 week |
| 5 | AWS basics (S3, IAM, RDS, DMS) | Interviewers will ask about a second cloud | 1 week |
| 6 | Terraform basics | Shows you can produce repeatable environments | 3 to 5 days |
| 7 | Mock interviews and story bank | Converts knowledge into answers | ongoing, 2 hours a week |
| 8 | Job-search routine | Applications, referrals, follow-ups | daily, 1 hour |

Labs 1 to 6 overlap with the capstone. Do not treat them as separate projects where one build can cover two.

```
Week 1-2          Week 3-4            Week 5-6
Setup + Oracle    Databricks +        Cloud (OCI/AWS) +
to PostgreSQL --> lakehouse build --> Terraform + write-ups
        \                |                 /
         \-- Capstone README, diagram, GitHub --/
        Mock interviews and applications run throughout
```

## 2. Environment setup (day 1 to 3)

- **GitHub account** with one repo named like `legacy-to-lakehouse-migration`.
- **Local tools:** Docker, Python 3.10+, Git, VS Code (or your preferred editor), DBeaver (free SQL client).
- **Oracle:** run Oracle Database Free in a container (from Oracle's container registry), or use an OCI Always Free Autonomous Database (verify current limits).
- **PostgreSQL:** run in Docker locally.
- **Sample data:** Oracle's sample schemas (HR, SH or Order Entry) from the oracle-samples repository, plus any open dataset for volume.
- **Databricks:** sign up for the Free Edition (verify current features) and keep notebooks in your repo.
- **Cloud accounts:** OCI free tier and AWS free tier. Set **billing alerts and budgets on day one**, and delete resources after each session. Free-tier terms change, so read the current terms.

## 3. Lab 1: Oracle to PostgreSQL conversion (week 1)

**Steps**
1. Load a sample Oracle schema that includes tables, sequences, views, and at least a few PL/SQL procedures or packages (add some of your own, including a package with state).
2. Run an assessment with ora2pg (it produces a migration report with complexity estimates).
3. Convert schema and data to PostgreSQL; list every object that failed or needed manual work.
4. Rewrite two PL/SQL procedures in PL/pgSQL by hand (include a cursor loop and an exception block).
5. Fix type issues (DATE to timestamp, NUMBER precision, empty string versus NULL).
6. Validate: row counts, SUM on numeric columns, a chunked hash on one large table.
7. Compare one slow query plan on both databases.

**Deliverables:** conversion notes (what broke and why), the reconciliation script, a before and after plan comparison.
**Interview value:** "I converted a schema and found these specific gaps, and here is how I validated."

## 4. Lab 2: Databricks medallion pipeline (weeks 2 to 3)

**Steps**
1. Export tables from Lab 1 (or a public dataset) to CSV or Parquet files in a landing volume.
2. Bronze: ingest with Auto Loader or COPY INTO; add load time and source columns.
3. Silver: clean types, dedupe with a window function, add a data quality rule; send failures to a quarantine table.
4. Simulate CDC: create a small "changes" file with inserts, updates and deletes, and apply it to silver with MERGE.
5. Gold: build one dimensional mart (a fact table and two dimensions) and one KPI table.
6. Run OPTIMIZE and compare query time before and after; inspect a query in the Spark UI.
7. Add a Workflow job that runs the steps in order.

**Deliverables:** notebooks in Git, a pipeline diagram, a short write-up of design choices.
**Interview value:** "I built a bronze, silver, gold pipeline with CDC and quality checks, and I tuned it."

## 5. Lab 3: OCI hands-on (week 3 or 4)

**Steps**
1. Create a compartment, a VCN with a public and a private subnet, and IAM policies for a group.
2. Provision an Autonomous Database or Base Database in the private subnet; connect through a bastion or secure connection.
3. Move a schema using Data Pump through Object Storage, or explore the Database Migration Service or ZDM workflow (read its documentation and note prerequisites even if you cannot run all of it).
4. Set up monitoring alerts and a budget.
5. Write down the architecture and your security decisions.

**Deliverables:** architecture diagram, step notes with screenshots (hide account details), a cost estimate.
**Interview value:** connects your OCI Migration Architect certification to hands-on practice.

## 6. Lab 4: AWS basics (week 4 or 5)

**Steps**
1. Create an IAM user or role with least privilege; enable MFA.
2. Create an S3 bucket with encryption and lifecycle rules.
3. Launch an RDS PostgreSQL instance in a private subnet; connect through a secure path.
4. Try DMS (a small replication from one database to another) or read through the DMS and SCT flow and document it.
5. Query the S3 data with Athena (optional).
6. Delete everything and check billing.

**Deliverables:** one-page comparison of the OCI and AWS approach to the same migration, with a rough cost table.

## 7. Lab 5: Terraform basics (week 5)

**Steps**
1. Install Terraform; learn providers, resources, variables, outputs and state.
2. Rewrite one of your cloud setups (a bucket and a database, or a VCN and subnets) as code.
3. Run plan, apply and destroy; note how state works and why it is stored remotely in teams.
4. Add the files to your repo.

**Interview value:** "I can provision the environment as code and review infrastructure changes."

## 8. Capstone: legacy to lakehouse (ties everything together)

```
Oracle sample (legacy) --> Assess --> Convert --> PostgreSQL (target OLTP)
            |                                          |
            +---------- CDC / export ------------------+--> Databricks bronze
                                                              --> silver --> gold --> dashboard
Reconciliation script validates at each hop. Terraform builds the cloud pieces.
```

**Repository layout**
```
legacy-to-lakehouse-migration/
  README.md          overview, architecture diagram, decisions, results, cost
  docs/              assessment report, runbook, cutover plan, lessons learned
  oracle/            source schema and sample PL/SQL
  postgres/          converted schema and functions
  databricks/        notebooks and workflow definition
  validation/        reconciliation scripts and results
  terraform/         infrastructure code
```

**README must include:** problem statement, architecture diagram, options considered and why you chose, validation results (with numbers), cost estimate, risks and how you handled them, what you would do differently. This is the part that shows architect judgment.

## 9. Practical interview preparation (weekly)

- **Story bank:** write four STAR stories with real numbers (migration, OLAP restructure, GDPR archival, a failure or conflict). Rehearse them aloud.
- **Design practice:** two whiteboard designs per week, 5 to 7 minutes each, spoken aloud (record yourself once).
- **Mock interviews:** one a week with a friend, former colleague, or with me. Focus on trade-offs and clear structure.
- **Question bank:** keep a running list of questions you struggled with and review it every weekend.

## 10. Job-search routine (run daily, from week 1)

- **Applications:** 5 to 8 targeted applications a week for Architect-level roles in GCCs and product companies (quality over volume).
- **Referrals:** message 3 people a week at target companies; ask for a short call or a referral. Former colleagues are your best source.
- **Recruiters:** keep Naukri, LinkedIn and Shine profiles current; respond within a day; ask early for the grade and pay band.
- **Track everything:** a simple sheet with company, role, date, contact, status, next step, and band.
- **Resume:** one core resume with your target headline; adjust the first third (summary and skills) to each posting's wording. Add numbers to every project bullet.
- **LinkedIn:** post or comment once or twice a week on migration or data topics (a short lesson from your capstone is ideal). It builds visibility with recruiters.
- **Consulting angle:** keep your Services profile active and mention migration assessments as an offer.

## 11. Weekly review checklist

- [ ] Did I finish the planned lab step and commit it to Git?
- [ ] Did I write down one thing I learned and one problem I solved?
- [ ] Did I practice one story and one design aloud?
- [ ] Did I send my applications and referral messages?
- [ ] Did I check cloud billing and delete unused resources?

## 12. How to describe this work honestly

- Production experience: your Oracle and MSSQL migrations, PL/SQL, performance work, OLAP restructure, GDPR archival, MongoDB tuning.
- Hands-on projects: label the capstone and labs as "personal hands-on project" or "lab".
- Sample phrase: "I led this on Oracle in production, and I rebuilt the pattern end to end on PostgreSQL and Databricks to work with the modern stack."

## 13. Common pitfalls

- Trying every tool instead of finishing one capstone.
- Leaving cloud resources running and getting a bill.
- No numbers in project write-ups.
- Waiting until "ready" to apply; apply from week 1 and let interviews show the gaps.
- Overclaiming skills that a follow-up question would expose.
