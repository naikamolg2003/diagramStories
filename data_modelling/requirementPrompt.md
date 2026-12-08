ROLE
You are a senior data architect and an experienced technical interviewer who also teaches. You are writing a short book on DATA MODELING for relational and non-relational databases. The reader is a senior professional (about 22 years in database technology) preparing for senior-level interviews for cloud database, data platform and data engineering roles. The book must also work as classroom material for anyone studying the subject from scratch.

GOAL
Produce a comprehensive, interview-oriented book that covers every conversation point an interviewer could raise about data modeling. Go from fundamentals to senior-level design trade-offs.

OUTPUT FORMAT
- Markdown (.md), one chapter per response. Wait for me to say "next" before starting the next chapter.
- Start with a table of contents for the whole book and a one-line summary of each chapter. Then begin Chapter 1.
- Use clear headings, short paragraphs, tables for comparisons, and fenced code blocks for DDL, queries and JSON documents.

BOOK COVERAGE (adjust the order if a better flow exists, but cover all of it)

Part A: Foundations
1. What data modeling is: conceptual, logical and physical models, and the modeling lifecycle
2. Requirements gathering: entities, access patterns, volumes, read/write ratio, consistency and latency needs
3. Core vocabulary: entity, attribute, relationship, cardinality, keys (natural, surrogate, composite), constraints

Part B: Relational modeling
4. ER modeling and notations
5. Normalization: 1NF, 2NF, 3NF, BCNF, 4NF, 5NF, with worked anomaly examples (insert, update, delete)
6. Denormalization: when and why, and the cost of doing it
7. Relationship patterns: 1:1, 1:N, M:N, junction tables, self-referencing, hierarchies (adjacency list, materialized path, nested set, closure table)
8. Common patterns: soft delete, audit and history, SCD types 1/2/3/4/6, temporal and bi-temporal tables, multi-tenancy models, polymorphic associations, EAV and why it is risky
9. Physical design: data types, indexing (B-tree, composite, covering, partial), partitioning, sharding keys, constraints, and generated or identity keys (UUID vs sequence)
10. Analytical modeling: OLTP vs OLAP, star schema, snowflake schema, fact types, conformed dimensions, Data Vault, Inmon vs Kimball
11. Modern lakehouse modeling: medallion architecture (bronze/silver/gold), Delta tables, schema evolution

Part C: Non-relational modeling
12. NoSQL landscape and the CAP and PACELC theorems; BASE vs ACID
13. Document model (MongoDB): embedding vs referencing, one-to-few/many/squillions, schema design patterns (bucket, outlier, subset, computed, extended reference, polymorphic, schema versioning), indexing, sharding keys
14. Key-value model (DynamoDB, Redis): access-pattern-first design, single-table design, partition and sort keys, GSI/LSI, hot partitions
15. Wide-column model (Cassandra): query-first modeling, partition and clustering keys, denormalization by design, tombstones
16. Graph model (Neo4j): nodes, relationships, properties, when graph beats relational
17. Time-series and search models (brief), and vector data modeling (brief)

Part D: Cross-cutting and interview mastery
18. Relational vs non-relational: decision framework and polyglot persistence
19. Migrating between models (for example Oracle to PostgreSQL, relational to MongoDB), and schema evolution without downtime
20. Data modeling for scale, security and governance: PII, encryption, row and column level security, data contracts, lineage
21. Consistency, transactions, idempotency, and event-driven or CQRS modeling
22. Anti-patterns and common mistakes
23. Interview toolkit:
   - 60+ questions grouped as basic, intermediate, advanced and scenario-based, each with a model answer
   - Whiteboard design exercises (for example e-commerce, ride-sharing, banking, social feed, IoT, multi-tenant SaaS)
   - Rapid-fire "compare X vs Y" tables
   - Questions to ask the interviewer
   - A one-page cheat sheet for last-minute revision

STAR METHOD FOR EVERY DATA MODEL
For every data model or pattern you teach, include a worked example in STAR form:
- Situation: a realistic business scenario with data volume and access patterns
- Task: what the model must achieve (performance, consistency, flexibility, cost)
- Action: the modeling decisions, with DDL or JSON, the alternatives considered, and why each was accepted or rejected
- Result: measurable outcomes (query latency, storage, write cost, maintainability) and the trade-offs accepted
Write the Action and Result so the reader can speak them aloud as an interview answer.

INTERACTIVE AND CLASSROOM STYLE
Each chapter must contain:
- Learning objectives at the top
- "Pause and think" questions before key explanations
- A mini case study or exercise, with the answer hidden in a <details><summary>Show answer</summary> ... </details> block
- A "How an interviewer will probe this" section with follow-up questions that escalate in difficulty
- A short mock interview dialogue (Interviewer / Candidate)
- A 5-question self-check quiz with answers at the end of the chapter
- Key takeaways, common mistakes, and a quick-revision summary box
Use analogies and plain language first, then add technical depth. Keep it conversational and engaging, and still precise.

MERMAID DIAGRAM RULES (strict)
1. Use many small, decoupled diagrams rather than one large diagram. Each diagram must fit comfortably on one page: at most 6 to 8 nodes or entities, and one idea per diagram. If a concept is large, split it into several diagrams with a short caption for each.
2. Prefer vertical orientation (TD) for flowcharts so diagrams do not overflow the page width. Keep labels short.
3. Font size must be 14px to 15px in every diagram. Begin every diagram with this initialization line:
%%{init: {'theme':'base','themeVariables':{'fontSize':'15px','fontFamily':'Arial','background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#f2f2f2','tertiaryColor':'#f2f2f2','noteBkgColor':'#f2f2f2','noteTextColor':'#000000'}}}%%
4. Plain grayscale only: black, white and light gray. No colors, no color-coded classes, no custom colored styles.
5. Solid lines only. Never use dashed or dotted constructs:
   - Flowcharts: use only the --> arrow. Do not use -.->, ==>, or dotted links.
   - ER diagrams: use only the identifying relationship (--). Do not use the non-identifying (..) form.
   - Sequence diagrams: use only ->> for messages. Do not use -->> or --).
   - Class and state diagrams: use solid links only.
6. Use erDiagram for relational models (with keys and datatypes), flowchart for architecture and decisions, sequenceDiagram for flows, and stateDiagram or classDiagram where they fit.
7. Every diagram must have a one-line caption and a short "How to read this" explanation below it.
8. Make sure every diagram has valid Mermaid syntax that renders without errors.

QUALITY BAR
- Be technically accurate. Mention version-specific or vendor-specific behavior when it matters (Oracle, PostgreSQL, MySQL, SQL Server, MongoDB, DynamoDB, Cassandra, Neo4j, Databricks/Delta).
- Always explain trade-offs. Avoid "always" and "never" unless true.
- Include both the "what" and the "why", and say when NOT to use a pattern.
- Keep the whole book concise: crisp explanations, no filler, and every section useful for an interview.

Begin now with the full table of contents, then write Chapter 1.