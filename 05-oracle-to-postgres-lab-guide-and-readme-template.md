# Oracle to PostgreSQL Lab Guide (Detailed) and Capstone README Template

Companion to 04-practical-focus-plan. Commands are typical examples; check each tool's current documentation for exact versions and flags.

## 1. What you will produce

```
Oracle (HR sample + your own PL/SQL)
        |
        v
ora2pg assessment report --> converted schema + data --> PostgreSQL
        |                                                    |
        +-------- reconciliation scripts compare ------------+
```

Outputs: assessment report, list of manual fixes, two hand-converted procedures, validation results, one query-plan comparison, README.

## 2. Setup

**Oracle (container).**
```bash
docker run -d --name oracle-free -p 1521:1521 \
  -e ORACLE_PWD=ChangeMe_123 \
  container-registry.oracle.com/database/free:latest
```
Service name is typically `FREEPDB1`. Wait until the logs say the database is ready (`docker logs -f oracle-free`).

**PostgreSQL (container).**
```bash
docker run -d --name pg -p 5432:5432 \
  -e POSTGRES_PASSWORD=ChangeMe_123 postgres:16
```
Create the target database: `createdb -h localhost -U postgres hr_target` (or use DBeaver).

**Sample schema.** Download Oracle's `db-sample-schemas` from the oracle-samples repository on GitHub and run the HR install script as instructed in its README (connect as a privileged user to the pluggable database, not the container root).

**ora2pg.** Install from your package manager or from source following its documentation (it needs Perl and the Oracle driver DBD::Oracle). If installation is painful, use a community Docker image or a Linux VM.

**Client tool:** DBeaver to browse both databases side by side.

## 3. Add realistic difficulty (important)

HR alone converts almost cleanly. Add these to Oracle so the lab teaches something:
- A **package** with a package-level variable and two procedures.
- A procedure using a **cursor loop** and an **exception block**.
- A view using `CONNECT BY` (for example, the employee-manager hierarchy).
- A query using `NVL`, `DECODE` and `ROWNUM`.
- A table with a `DATE` column that stores time, and a column that holds empty strings.
- A trigger and a sequence-based primary key.
- A `CLOB` column.

## 4. Step-by-step

**Step 1: Configure ora2pg.** Create a project folder and copy the sample config (`ora2pg --project_base . --init_project hr_migration`). In `config/ora2pg.conf` set:
```
ORACLE_DSN   dbi:Oracle:host=localhost;service_name=FREEPDB1;port=1521
ORACLE_USER  hr
ORACLE_PWD   ChangeMe_123
SCHEMA       HR
```

**Step 2: Run the assessment.**
```bash
ora2pg -c config/ora2pg.conf -t SHOW_REPORT --estimate_cost --dump_as_html > reports/report.html
```
Read the report: object counts, migration level (complexity), estimated person-days, items needing manual work. Screenshot it for your README. This is exactly what a client assessment looks like.

**Step 3: Export schema objects.** Run once per type and keep the SQL files under version control:
```bash
for t in TABLE SEQUENCE VIEW PROCEDURE FUNCTION PACKAGE TRIGGER; do
  ora2pg -c config/ora2pg.conf -t $t -o ${t,,}.sql -b schema/
done
```

**Step 4: Load the schema into PostgreSQL** in a sensible order: tables, sequences, then code objects.
```bash
psql -h localhost -U postgres -d hr_target -f schema/table.sql
psql -h localhost -U postgres -d hr_target -f schema/sequence.sql
```
Record every error. Keep a table with columns: object, problem, cause, fix, effort.

**Step 5: Load the data.**
```bash
ora2pg -c config/ora2pg.conf -t COPY -o data.sql -b data/
psql -h localhost -U postgres -d hr_target -f data/data.sql
```
(Alternatively, set `PG_DSN` in the config and import directly.) Check that sequences continue from the right values after load (`setval`).

**Step 6: Fix the code objects by hand.** Typical conversions:

Oracle:
```sql
CREATE OR REPLACE PROCEDURE raise_salary(p_dept NUMBER, p_pct NUMBER) IS
  CURSOR c IS SELECT employee_id, salary FROM employees
              WHERE department_id = p_dept FOR UPDATE;
BEGIN
  FOR r IN c LOOP
    UPDATE employees SET salary = r.salary * (1 + p_pct/100)
    WHERE CURRENT OF c;
  END LOOP;
  COMMIT;
EXCEPTION WHEN OTHERS THEN ROLLBACK; RAISE;
END;
```
PostgreSQL:
```sql
CREATE OR REPLACE PROCEDURE raise_salary(p_dept numeric, p_pct numeric)
LANGUAGE plpgsql AS $$
DECLARE r record;
BEGIN
  FOR r IN SELECT employee_id, salary FROM employees
           WHERE department_id = p_dept FOR UPDATE LOOP
    UPDATE employees SET salary = r.salary * (1 + p_pct/100)
    WHERE employee_id = r.employee_id;
  END LOOP;
EXCEPTION WHEN OTHERS THEN RAISE;
END; $$;
```
Lessons to write down: no `WHERE CURRENT OF` for implicit loops (update by key), the transaction is controlled by the caller, and an exception block automatically rolls back the block's changes (it uses a subtransaction, which has a performance cost in hot loops).

Other common rewrites:

| Oracle | PostgreSQL |
|---|---|
| `NVL(a,b)` | `COALESCE(a,b)` |
| `DECODE(x,1,'A','B')` | `CASE WHEN x=1 THEN 'A' ELSE 'B' END` |
| `WHERE ROWNUM <= 10` | `LIMIT 10` (or `FETCH FIRST 10 ROWS ONLY`) |
| `SELECT sysdate FROM dual` | `SELECT now()` |
| `CONNECT BY PRIOR` | `WITH RECURSIVE ...` |
| `a.id = b.id(+)` | `a LEFT JOIN b ON a.id = b.id` |
| Package with state | A schema of functions; keep shared state in a table or a session setting |

**Step 7: Validate.**

1. Counts per table (run on both and compare).
2. Aggregates on numeric and date columns: `SUM`, `MIN`, `MAX`.
3. Row-level hash comparison on key tables. Use the same canonical string on both sides, then compare in Python.

Oracle:
```sql
SELECT employee_id,
       LOWER(RAWTOHEX(STANDARD_HASH(employee_id||'|'||NVL(last_name,'')||'|'||TO_CHAR(salary),'MD5'))) AS h
FROM employees;
```
PostgreSQL:
```sql
SELECT employee_id,
       md5(employee_id::text||'|'||coalesce(last_name,'')||'|'||salary::text) AS h
FROM employees;
```
Careful: number and date formatting must match exactly on both sides (for example `24000` versus `24000.00`), or normalize with explicit formatting. Differences you find are findings, and they go in your README.

4. Special checks: rows where an Oracle empty string became NULL (and vice versa), time portions of DATE columns, character set and trailing spaces, sequence values.

**Step 8: Compare performance.** Pick one join or aggregate query:
- Oracle: `EXPLAIN PLAN FOR ...; SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);`
- PostgreSQL: `EXPLAIN (ANALYZE, BUFFERS) ...;`
Note plan differences, missing indexes, and timing. Run `ANALYZE` in PostgreSQL after loading data so statistics exist.

**Step 9: Rehearse a cutover** on paper: freeze window, final delta load, validation gates, application switch, rollback trigger. Write the runbook with time estimates.

## 5. Troubleshooting

| Symptom | Likely cause |
|---|---|
| ora2pg cannot connect | Wrong service name or the container is still starting; check `docker logs`, port 1521 and the DSN |
| Data load fails on a column | Type mismatch or an invalid character; check the error row and the column mapping |
| Counts match but report totals differ | NULL versus empty string, rounding, or timestamp truncation |
| Sequence collision after load | Sequence not reset; use `setval` to the max key |
| Slow queries in PostgreSQL | Statistics missing (`ANALYZE`), missing index, or an implicit type cast blocking index use |

## 6. What to say in an interview about this lab

"I took an Oracle schema with packages, hierarchical queries and a trigger, ran ora2pg for assessment, converted it, and validated with counts, aggregates and row hashes. The data moved cleanly. The effort was in the PL/SQL, especially package state and exception behavior, and in subtle data differences like empty strings. I documented each issue and its fix."

## 7. Capstone README template

```
# Legacy to Lakehouse: Oracle to PostgreSQL and Databricks

## 1. Problem and goals
What legacy system (sample) was modeled, what outcomes were targeted (downtime, cost, analytics).

## 2. Architecture
Diagram of source, target, ingestion, medallion layers, governance.

## 3. Assessment results
Object counts, complexity, estimated effort, top risks (paste the ora2pg report summary).

## 4. Strategy and decisions
Options considered (rehost, replatform, refactor), what you chose, and why. Trade-offs.

## 5. Conversion notes
Table of issues: object, problem, cause, fix, effort.

## 6. Validation
Methods used and results with numbers: counts, aggregates, hash differences found and resolved.

## 7. Lakehouse pipeline
Bronze, silver, gold design, CDC approach, data quality rules, optimization results.

## 8. Security and governance
Access model, encryption, handling of personal data, retention and deletion approach.

## 9. Cost estimate
Assumptions, monthly cost by component, levers to reduce it.

## 10. Cutover and rollback plan
Steps, timings, go/no-go criteria.

## 11. Results and lessons learned
What worked, what did not, what you would change.

## 12. How to run
Prerequisites, commands, folder structure.
```

Keep the language factual and mark it clearly as a personal hands-on project.

## 8. Quick checklist

- [ ] Oracle and PostgreSQL containers running
- [ ] Added package, cursor loop, CONNECT BY view, trigger, CLOB, empty-string data
- [ ] ora2pg report saved
- [ ] Schema and data converted and loaded
- [ ] Two procedures hand-converted with notes
- [ ] Validation script run and results recorded
- [ ] One plan comparison written up
- [ ] Cutover runbook drafted
- [ ] README completed and pushed to GitHub
