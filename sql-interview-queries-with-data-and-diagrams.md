# Most Commonly Asked SQL Queries — Explained with Data and Diagrams

A hands-on SQL interview and practice guide. Every query is shown with **sample data, the exact result, and a plain explanation**, and key patterns have **grayscale, solid-line diagrams** (Mermaid `neutral` theme: no colors, no dashed lines).

> **Viewing tip:** Diagrams render in GitHub, GitLab, Obsidian, VS Code (Mermaid Markdown preview extension) and most Markdown tools.
>
> **Dialect note:** Queries use ANSI SQL that runs on **PostgreSQL** as written. Oracle, SQL Server and MySQL differences are flagged next to each query and summarised in [Section 18](#18-dialect-differences).

---

## Contents

0. [Executive Summary](#0-executive-summary)
1. [Sample Dataset (create it and practise)](#1-sample-dataset)
2. [How a SQL Query Executes](#2-how-a-sql-query-executes)
3. [Basic Queries: Filtering, NULLs, CASE, COUNT](#3-basic-queries)
4. [Aggregation: GROUP BY, HAVING, Pivot](#4-aggregation)
5. [Joins](#5-joins)
6. [Subqueries: IN, EXISTS, Correlated](#6-subqueries)
7. [Set Operations](#7-set-operations)
8. [Nth Highest and Top-N Queries](#8-nth-highest-and-top-n)
9. [Window Functions](#9-window-functions)
10. [CTEs and Recursive Queries](#10-ctes-and-recursive-queries)
11. [Duplicates: Find and Delete](#11-duplicates)
12. [Gaps and Islands, Consecutive Sequences](#12-gaps-and-islands)
13. [Date and Time Queries](#13-date-and-time-queries)
14. [String Queries](#14-string-queries)
15. [DML: INSERT, UPDATE, DELETE, MERGE](#15-dml)
16. [Relational Division ("for every / for all")](#16-relational-division)
17. [Writing Fast SQL: Common Mistakes](#17-writing-fast-sql)
18. [Dialect Differences](#18-dialect-differences)
19. [Concept Questions Asked Along with Queries](#19-concept-questions)
20. [50 Practice Questions](#20-practice-questions)
21. [Pattern Cheat Sheet](#21-pattern-cheat-sheet)

---

<a id="0-executive-summary"></a>
## 0. Executive Summary

Most SQL interview questions are variations of **about 15 patterns**:

| Pattern | Typical question | Key technique |
|---|---|---|
| Nth highest | 2nd highest salary | `DENSE_RANK()` or distinct subquery |
| Top-N per group | Top 2 salaries per department | `ROW_NUMBER` / `DENSE_RANK` with `PARTITION BY` |
| Duplicates | Find and delete duplicate emails | `GROUP BY ... HAVING COUNT(*) > 1`, `ROW_NUMBER` |
| Anti-join | Customers with no orders | `NOT EXISTS` / `LEFT JOIN ... IS NULL` |
| Above average | Employees earning more than dept average | Correlated subquery or window `AVG() OVER` |
| Self join | Employee and manager names | Join table to itself |
| Running total | Cumulative sales | `SUM() OVER (ORDER BY ...)` |
| Period comparison | Month-over-month growth | `LAG()` |
| Gaps and islands | Longest login streak | Date minus `ROW_NUMBER` |
| Hierarchy | Org chart levels | Recursive CTE |
| Pivot | Sales by city and month | `CASE` inside `SUM` |
| For-all | Customers who ordered every month | `GROUP BY ... HAVING COUNT(DISTINCT) = total` |
| Set logic | In January but not February | `EXCEPT` / `INTERSECT` |
| NULL traps | `NOT IN` with NULL returns nothing | `NOT EXISTS`, `COALESCE` |
| Upsert | Insert or update from staging | `MERGE` |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Read the question"] --> B["Identify the pattern<br/>(table above)"]
    B --> C["Write on sample data<br/>and predict the result"]
    C --> D["Write the query"]
    D --> E["Check edge cases<br/>NULLs, ties, empty groups"]
    E --> F["Mention performance<br/>and alternatives"]
```

---

<a id="1-sample-dataset"></a>
## 1. Sample Dataset

Two small business domains are used throughout: **HR** (employees and departments) and **Sales** (customers and orders), plus a few helper tables.

### 1.1 Entity Relationship Picture

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    D["departments<br/>PK dept_id<br/>dept_name"] ---|"1 to many"| E["employees<br/>PK emp_id<br/>dept_id FK<br/>manager_id FK to employees<br/>salary, hire_date"]
    E ---|"self reference<br/>manager"| E
    C["customers<br/>PK customer_id<br/>customer_name, city"] ---|"1 to many"| O["orders<br/>PK order_id<br/>customer_id FK<br/>order_date, amount"]
```

### 1.2 The Tables and Data

**departments**

| dept_id | dept_name |
|---|---|
| 10 | HR |
| 20 | IT |
| 30 | Sales |
| 40 | Finance |

**employees** (note: Asha has no manager, Rahul has no department, Finance has no employees)

| emp_id | emp_name | dept_id | manager_id | salary | hire_date |
|---|---|---|---|---|---|
| 1 | Asha | 20 | NULL | 200000 | 2015-03-01 |
| 2 | Ravi | 20 | 1 | 120000 | 2018-06-15 |
| 3 | Meera | 20 | 1 | 120000 | 2019-01-10 |
| 4 | Kiran | 20 | 2 | 125000 | 2021-07-01 |
| 5 | Neha | 10 | 1 | 80000 | 2017-02-20 |
| 6 | Sanjay | 10 | 5 | 60000 | 2022-09-05 |
| 7 | Priya | 30 | 1 | 110000 | 2016-11-11 |
| 8 | Arjun | 30 | 7 | 70000 | 2020-03-30 |
| 9 | Divya | 30 | 7 | 70000 | 2023-01-16 |
| 10 | Rahul | NULL | 1 | 50000 | 2024-04-01 |

**customers**

| customer_id | customer_name | city |
|---|---|---|
| 1 | Anil | Pune |
| 2 | Bina | Mumbai |
| 3 | Chetan | Pune |
| 4 | Deepa | Delhi |
| 5 | Esha | Mumbai |

**orders** (Deepa has no orders)

| order_id | customer_id | order_date | amount |
|---|---|---|---|
| 101 | 1 | 2026-01-05 | 500 |
| 102 | 1 | 2026-01-20 | 700 |
| 103 | 2 | 2026-01-22 | 300 |
| 104 | 3 | 2026-02-03 | 1200 |
| 105 | 1 | 2026-02-10 | 400 |
| 106 | 2 | 2026-02-15 | 600 |
| 107 | 3 | 2026-03-01 | 800 |
| 108 | 5 | 2026-03-05 | 250 |
| 109 | 2 | 2026-03-18 | 900 |

**Helper tables**

`contacts` (for duplicates)

| id | email |
|---|---|
| 1 | a@x.com |
| 2 | b@x.com |
| 3 | a@x.com |
| 4 | c@x.com |
| 5 | b@x.com |
| 6 | a@x.com |

`logins` (for streaks)

| user_id | login_date |
|---|---|
| 1 | 2026-03-01 |
| 1 | 2026-03-02 |
| 1 | 2026-03-03 |
| 1 | 2026-03-05 |
| 1 | 2026-03-06 |
| 1 | 2026-03-09 |

`invoices` (for gaps): invoice_no = 1001, 1002, 1003, 1005, 1006, 1009

`products` and `product_staging` (for MERGE)

| product_id | product_name | price | | product_id | product_name | price |
|---|---|---|---|---|---|---|
| 1 | Pen | 10 | | 2 | Book | 55 |
| 2 | Book | 50 | | 4 | Cap | 80 |
| 3 | Bag | 300 | | | | |

(Left side is `products`, right side is `product_staging`.)

### 1.3 Create Script (PostgreSQL; see notes for Oracle)

```sql
CREATE TABLE departments (dept_id INT PRIMARY KEY, dept_name VARCHAR(30));
INSERT INTO departments VALUES (10,'HR'),(20,'IT'),(30,'Sales'),(40,'Finance');

CREATE TABLE employees (
  emp_id INT PRIMARY KEY, emp_name VARCHAR(30), dept_id INT,
  manager_id INT, salary INT, hire_date DATE);
INSERT INTO employees VALUES
 (1,'Asha',20,NULL,200000,DATE '2015-03-01'),
 (2,'Ravi',20,1,120000,DATE '2018-06-15'),
 (3,'Meera',20,1,120000,DATE '2019-01-10'),
 (4,'Kiran',20,2,125000,DATE '2021-07-01'),
 (5,'Neha',10,1,80000,DATE '2017-02-20'),
 (6,'Sanjay',10,5,60000,DATE '2022-09-05'),
 (7,'Priya',30,1,110000,DATE '2016-11-11'),
 (8,'Arjun',30,7,70000,DATE '2020-03-30'),
 (9,'Divya',30,7,70000,DATE '2023-01-16'),
 (10,'Rahul',NULL,1,50000,DATE '2024-04-01');

CREATE TABLE customers (customer_id INT PRIMARY KEY, customer_name VARCHAR(30), city VARCHAR(30));
INSERT INTO customers VALUES (1,'Anil','Pune'),(2,'Bina','Mumbai'),(3,'Chetan','Pune'),
                             (4,'Deepa','Delhi'),(5,'Esha','Mumbai');

CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT, order_date DATE, amount INT);
INSERT INTO orders VALUES
 (101,1,DATE '2026-01-05',500),(102,1,DATE '2026-01-20',700),(103,2,DATE '2026-01-22',300),
 (104,3,DATE '2026-02-03',1200),(105,1,DATE '2026-02-10',400),(106,2,DATE '2026-02-15',600),
 (107,3,DATE '2026-03-01',800),(108,5,DATE '2026-03-05',250),(109,2,DATE '2026-03-18',900);

CREATE TABLE contacts (id INT PRIMARY KEY, email VARCHAR(50));
INSERT INTO contacts VALUES (1,'a@x.com'),(2,'b@x.com'),(3,'a@x.com'),(4,'c@x.com'),(5,'b@x.com'),(6,'a@x.com');

CREATE TABLE logins (user_id INT, login_date DATE);
INSERT INTO logins VALUES (1,DATE '2026-03-01'),(1,DATE '2026-03-02'),(1,DATE '2026-03-03'),
                          (1,DATE '2026-03-05'),(1,DATE '2026-03-06'),(1,DATE '2026-03-09');

CREATE TABLE invoices (invoice_no INT);
INSERT INTO invoices VALUES (1001),(1002),(1003),(1005),(1006),(1009);

CREATE TABLE products (product_id INT PRIMARY KEY, product_name VARCHAR(30), price INT);
INSERT INTO products VALUES (1,'Pen',10),(2,'Book',50),(3,'Bag',300);
CREATE TABLE product_staging (product_id INT, product_name VARCHAR(30), price INT);
INSERT INTO product_staging VALUES (2,'Book',55),(4,'Cap',80);
```

> **Oracle note:** multi-row `VALUES` is not supported. Use one `INSERT` per row or `INSERT ALL ... SELECT 1 FROM dual`. Use `VARCHAR2`, and `NUMBER` if you prefer. `DATE '2026-01-05'` literals work in Oracle too.

### 1.4 Types of SQL Statements

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    SQL["SQL"]
    SQL --> DQL["DQL (query)<br/>SELECT"]
    SQL --> DML["DML (data change)<br/>INSERT, UPDATE, DELETE, MERGE"]
    SQL --> DDL["DDL (structure)<br/>CREATE, ALTER, DROP, TRUNCATE"]
    SQL --> DCL["DCL (access)<br/>GRANT, REVOKE"]
    SQL --> TCL["TCL (transactions)<br/>COMMIT, ROLLBACK, SAVEPOINT"]
```

---

<a id="2-how-a-sql-query-executes"></a>
## 2. How a SQL Query Executes

You **write** `SELECT` first, but the database **logically evaluates** it in a different order. Knowing this explains why you cannot use a `SELECT` alias in `WHERE`, and why `HAVING` exists.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["1. FROM / JOIN<br/>build the row set"] --> B["2. WHERE<br/>filter rows"] --> C["3. GROUP BY<br/>make groups"] --> D["4. HAVING<br/>filter groups"] --> E["5. SELECT<br/>compute columns,<br/>window functions"] --> F["6. DISTINCT"] --> G["7. ORDER BY"] --> H["8. LIMIT / FETCH"]
```

Worked illustration for:

```sql
SELECT dept_id, COUNT(*) AS cnt
FROM employees
WHERE salary >= 70000
GROUP BY dept_id
HAVING COUNT(*) >= 2
ORDER BY cnt DESC;
```

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S0["employees<br/>10 rows"] --> S1["WHERE salary >= 70000<br/>removes Sanjay 60000, Rahul 50000<br/>8 rows left"]
    S1 --> S2["GROUP BY dept_id<br/>IT: 4 rows<br/>HR: 1 row (Neha)<br/>Sales: 3 rows"]
    S2 --> S3["HAVING COUNT(*) >= 2<br/>drops HR (count 1)"]
    S3 --> S4["SELECT and ORDER BY<br/>IT 4, Sales 3"]
```

**Result**

| dept_id | cnt |
|---|---|
| 20 | 4 |
| 30 | 3 |

---

<a id="3-basic-queries"></a>
## 3. Basic Queries

### Q3.1 Filtering and sorting

```sql
SELECT emp_name, salary
FROM employees
WHERE dept_id = 20 AND salary > 120000
ORDER BY salary DESC;
```

| emp_name | salary |
|---|---|
| Asha | 200000 |
| Kiran | 125000 |

Ravi and Meera earn exactly 120000, so `> 120000` excludes them.

### Q3.2 BETWEEN, IN, LIKE

```sql
-- hired between 2018 and 2020 (BETWEEN is inclusive on both ends)
SELECT emp_name, hire_date FROM employees
WHERE hire_date BETWEEN DATE '2018-01-01' AND DATE '2020-12-31';
```

| emp_name | hire_date |
|---|---|
| Ravi | 2018-06-15 |
| Meera | 2019-01-10 |
| Arjun | 2020-03-30 |

```sql
SELECT emp_name FROM employees WHERE dept_id IN (10, 30);   -- Neha, Sanjay, Priya, Arjun, Divya
SELECT emp_name FROM employees WHERE emp_name LIKE 'A%';    -- Asha, Arjun
```

`%` = any number of characters, `_` = exactly one character.

### Q3.3 NULL handling (very frequently tested)

```sql
SELECT emp_name FROM employees WHERE dept_id = NULL;   -- returns NO rows (wrong)
SELECT emp_name FROM employees WHERE dept_id IS NULL;  -- returns Rahul (correct)
```

`NULL` means "unknown". Any comparison with `NULL` (`=`, `<>`, `<`) gives UNKNOWN, not TRUE, so the row is dropped. Use `IS NULL` / `IS NOT NULL`.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    X["5 = NULL"] --> U["UNKNOWN"]
    Y["NULL = NULL"] --> U
    Z["NULL <> 3"] --> U
    U --> R["Row is NOT returned by WHERE"]
```

**Replace NULL with a value**

```sql
SELECT e.emp_name, COALESCE(d.dept_name, 'Unassigned') AS dept
FROM employees e LEFT JOIN departments d ON d.dept_id = e.dept_id
WHERE e.emp_id IN (1, 10);
```

| emp_name | dept |
|---|---|
| Asha | IT |
| Rahul | Unassigned |

(Oracle also has `NVL`, SQL Server `ISNULL`; `COALESCE` is portable.)

### Q3.4 CASE expression (salary bands)

```sql
SELECT CASE WHEN salary >= 150000 THEN 'High'
            WHEN salary >=  80000 THEN 'Medium'
            ELSE 'Low' END AS band,
       COUNT(*) AS emp_count
FROM employees
GROUP BY CASE WHEN salary >= 150000 THEN 'High'
              WHEN salary >=  80000 THEN 'Medium'
              ELSE 'Low' END;
```

| band | emp_count |
|---|---|
| High | 1 |
| Medium | 5 |
| Low | 4 |

High: Asha. Medium: Kiran, Ravi, Meera, Priya, Neha. Low: Arjun, Divya, Sanjay, Rahul.

### Q3.5 COUNT(*) vs COUNT(column) vs COUNT(DISTINCT column)

```sql
SELECT COUNT(*) AS all_rows, COUNT(dept_id) AS non_null_dept, COUNT(DISTINCT dept_id) AS distinct_dept
FROM employees;
```

| all_rows | non_null_dept | distinct_dept |
|---|---|---|
| 10 | 9 | 3 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    V["dept_id values<br/>20,20,20,20,10,10,30,30,30,NULL"] --> A["COUNT(*) = 10<br/>counts rows"]
    V --> B["COUNT(dept_id) = 9<br/>ignores NULL"]
    V --> C["COUNT(DISTINCT dept_id) = 3<br/>unique non-null values"]
```

---

<a id="4-aggregation"></a>
## 4. Aggregation

### Q4.1 Department summary

```sql
SELECT d.dept_name,
       COUNT(*)      AS emp_count,
       AVG(e.salary) AS avg_salary,
       MAX(e.salary) AS max_salary,
       MIN(e.salary) AS min_salary,
       SUM(e.salary) AS total_salary
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_name;
```

| dept_name | emp_count | avg_salary | max_salary | min_salary | total_salary |
|---|---|---|---|---|---|
| HR | 2 | 70000.00 | 80000 | 60000 | 140000 |
| IT | 4 | 141250.00 | 200000 | 120000 | 565000 |
| Sales | 3 | 83333.33 | 110000 | 70000 | 250000 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    R["Joined rows (9)"] --> G1["Group IT<br/>Asha 200000, Kiran 125000,<br/>Ravi 120000, Meera 120000"]
    R --> G2["Group HR<br/>Neha 80000, Sanjay 60000"]
    R --> G3["Group Sales<br/>Priya 110000, Arjun 70000, Divya 70000"]
    G1 --> A1["count 4, avg 141250, max 200000"]
    G2 --> A2["count 2, avg 70000, max 80000"]
    G3 --> A3["count 3, avg 83333.33, max 110000"]
```

Rahul (no department) disappears because of the inner join. Finance also disappears (no employees).

**Rule:** every column in `SELECT` must be either inside an aggregate function or listed in `GROUP BY`.

### Q4.2 Include departments with zero employees

```sql
SELECT d.dept_name, COUNT(e.emp_id) AS emp_count
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_name;
```

| dept_name | emp_count |
|---|---|
| Finance | 0 |
| HR | 2 |
| IT | 4 |
| Sales | 3 |

Use `COUNT(e.emp_id)` (not `COUNT(*)`), otherwise Finance would show 1 because the outer join produces one row with NULLs.

### Q4.3 WHERE vs HAVING

```sql
-- departments whose AVERAGE salary is above 80000
SELECT d.dept_name, AVG(e.salary) AS avg_salary
FROM employees e JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_name
HAVING AVG(e.salary) > 80000;
```

| dept_name | avg_salary |
|---|---|
| IT | 141250.00 |
| Sales | 83333.33 |

`WHERE` filters **rows before grouping**; `HAVING` filters **groups after aggregation**. You cannot use an aggregate in `WHERE`.

### Q4.4 Conditional aggregation

```sql
-- how many employees per department earn 100000 or more?
SELECT d.dept_name,
       SUM(CASE WHEN e.salary >= 100000 THEN 1 ELSE 0 END) AS high_earners
FROM employees e JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_name;
```

| dept_name | high_earners |
|---|---|
| HR | 0 |
| IT | 4 |
| Sales | 1 |

### Q4.5 Pivot: sales by city across months

```sql
SELECT c.city,
  SUM(CASE WHEN EXTRACT(MONTH FROM o.order_date) = 1 THEN o.amount ELSE 0 END) AS jan,
  SUM(CASE WHEN EXTRACT(MONTH FROM o.order_date) = 2 THEN o.amount ELSE 0 END) AS feb,
  SUM(CASE WHEN EXTRACT(MONTH FROM o.order_date) = 3 THEN o.amount ELSE 0 END) AS mar
FROM orders o JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.city;
```

| city | jan | feb | mar |
|---|---|---|---|
| Mumbai | 300 | 600 | 1150 |
| Pune | 1200 | 1600 | 800 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    L["Long format<br/>city, month, amount<br/>one row per order"] --> P["CASE inside SUM<br/>puts each amount into its month column"] --> W["Wide format<br/>one row per city,<br/>one column per month"]
```

Check: Mumbai March = Bina 900 + Esha 250 = 1150. Oracle and SQL Server also have a `PIVOT` clause; the `CASE` form works everywhere.

### Q4.6 Percentage contribution

```sql
SELECT c.customer_name,
       SUM(o.amount) AS total,
       ROUND(100.0 * SUM(o.amount) / SUM(SUM(o.amount)) OVER (), 2) AS pct_of_total
FROM orders o JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.customer_name
ORDER BY total DESC;
```

| customer_name | total | pct_of_total |
|---|---|---|
| Chetan | 2000 | 35.40 |
| Bina | 1800 | 31.86 |
| Anil | 1600 | 28.32 |
| Esha | 250 | 4.42 |

`SUM(SUM(amount)) OVER ()` is the grand total (5650) computed after grouping.

---

<a id="5-joins"></a>
## 5. Joins

### 5.1 How Rows Match

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    subgraph EMP["employees"]
        E1["Asha, Ravi, Meera, Kiran<br/>dept 20"]
        E2["Neha, Sanjay<br/>dept 10"]
        E3["Priya, Arjun, Divya<br/>dept 30"]
        E4["Rahul<br/>dept NULL"]
    end
    subgraph DEP["departments"]
        D1["20 IT"]
        D2["10 HR"]
        D3["30 Sales"]
        D4["40 Finance"]
    end
    E1 --- D1
    E2 --- D2
    E3 --- D3
```

Rahul matches nothing. Finance matches nothing.

### 5.2 Join Types and Row Counts

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    J["Join employees to departments"]
    J --> IN["INNER JOIN<br/>only matched rows<br/>9 rows<br/>(no Rahul, no Finance)"]
    J --> LE["LEFT JOIN (employees left)<br/>all employees plus matches<br/>10 rows<br/>(Rahul with NULL department)"]
    J --> RI["RIGHT JOIN<br/>all departments plus matches<br/>10 rows<br/>(Finance with NULL employee)"]
    J --> FU["FULL OUTER JOIN<br/>everything from both sides<br/>11 rows<br/>(Rahul and Finance both appear)"]
    J --> CR["CROSS JOIN<br/>every combination<br/>10 x 4 = 40 rows"]
```

```sql
SELECT e.emp_name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL OR d.dept_id IS NULL;
```

| emp_name | dept_name |
|---|---|
| Rahul | NULL |
| NULL | Finance |

This "mismatch report" (rows present on only one side) is a classic data reconciliation query.

### Q5.1 Customers with no orders (anti-join), three ways

```sql
-- 1) NOT EXISTS (recommended)
SELECT c.customer_name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- 2) LEFT JOIN ... IS NULL
SELECT c.customer_name FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;

-- 3) NOT IN (beware NULLs)
SELECT customer_name FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);
```

All three return **Deepa**.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    C["customers<br/>1 Anil, 2 Bina, 3 Chetan,<br/>4 Deepa, 5 Esha"] --> LJ["LEFT JOIN orders"]
    LJ --> M["Matched: 1, 2, 3, 5"]
    LJ --> U["Unmatched: 4 Deepa<br/>order columns are NULL"]
    U --> F["WHERE o.order_id IS NULL<br/>keeps only Deepa"]
```

### Q5.2 The NOT IN trap (asked very often)

```sql
-- departments with no employees
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees);
```

**Result: no rows** (expected Finance).

Why: the subquery returns `20, 20, 20, 20, 10, 10, 30, 30, 30, NULL`. For Finance, `40 NOT IN (..., NULL)` becomes `40 <> 20 AND ... AND 40 <> NULL`, and `40 <> NULL` is UNKNOWN, so the whole condition is never TRUE.

```sql
-- correct
SELECT dept_name FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
```

| dept_name |
|---|
| Finance |

**Rule:** prefer `NOT EXISTS`; if you must use `NOT IN`, filter NULLs in the subquery (`WHERE dept_id IS NOT NULL`).

### Q5.3 Semi-join: departments that have employees

```sql
SELECT dept_name FROM departments d
WHERE EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
```

| dept_name |
|---|
| HR |
| IT |
| Sales |

`EXISTS` stops at the first match, and it never duplicates the outer row (a join would repeat a department once per employee).

### Q5.4 Self join: employee and manager

```sql
SELECT e.emp_name AS employee, m.emp_name AS manager
FROM employees e
LEFT JOIN employees m ON m.emp_id = e.manager_id
ORDER BY e.emp_id;
```

| employee | manager |
|---|---|
| Asha | NULL |
| Ravi | Asha |
| Meera | Asha |
| Kiran | Ravi |
| Neha | Asha |
| Sanjay | Neha |
| Priya | Asha |
| Arjun | Priya |
| Divya | Priya |
| Rahul | Asha |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    A["Asha"] --> R["Ravi"]
    A --> M["Meera"]
    A --> N["Neha"]
    A --> P["Priya"]
    A --> H["Rahul"]
    R --> K["Kiran"]
    N --> S["Sanjay"]
    P --> AR["Arjun"]
    P --> DV["Divya"]
```

The same table appears twice (alias `e` for the employee, `m` for the manager). `LEFT JOIN` keeps Asha, who has no manager.

### Q5.5 Employees who earn more than their manager

```sql
SELECT e.emp_name, e.salary, m.emp_name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON m.emp_id = e.manager_id
WHERE e.salary > m.salary;
```

| emp_name | salary | manager | manager_salary |
|---|---|---|---|
| Kiran | 125000 | Ravi | 120000 |

### Q5.6 Managers and number of direct reports

```sql
SELECT m.emp_name AS manager, COUNT(*) AS direct_reports
FROM employees e JOIN employees m ON m.emp_id = e.manager_id
GROUP BY m.emp_name
ORDER BY direct_reports DESC;
```

| manager | direct_reports |
|---|---|
| Asha | 5 |
| Priya | 2 |
| Neha | 1 |
| Ravi | 1 |

Employees with **no** reports (leaf nodes): Meera, Kiran, Sanjay, Arjun, Divya, Rahul (use `NOT EXISTS` against `manager_id`).

### Q5.7 Cross join

```sql
SELECT s.size, c.color
FROM (SELECT 'S' AS size UNION ALL SELECT 'M') s
CROSS JOIN (SELECT 'Red' AS color UNION ALL SELECT 'Blue' UNION ALL SELECT 'Green') c;
```

2 sizes x 3 colors = **6 rows** (S-Red, S-Blue, S-Green, M-Red, M-Blue, M-Green). Useful for generating combinations or filling a calendar grid. A missing join condition accidentally creates a Cartesian product.

### Q5.8 Customer totals including customers without orders

```sql
SELECT c.customer_name, COALESCE(SUM(o.amount), 0) AS total, COUNT(o.order_id) AS orders
FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_name
ORDER BY total DESC;
```

| customer_name | total | orders |
|---|---|---|
| Chetan | 2000 | 2 |
| Bina | 1800 | 3 |
| Anil | 1600 | 3 |
| Esha | 250 | 1 |
| Deepa | 0 | 0 |

**Common mistake:** putting a filter on the right table in `WHERE` (for example `WHERE o.order_date >= ...`) turns the LEFT JOIN into an INNER JOIN. Put such filters in the `ON` clause to keep unmatched rows.

---

<a id="6-subqueries"></a>
## 6. Subqueries

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    SQ["Subquery types"]
    SQ --> SC["Scalar<br/>returns one value<br/>used in SELECT or WHERE"]
    SQ --> ML["Multi-row<br/>returns a list<br/>used with IN, ANY, ALL"]
    SQ --> CO["Correlated<br/>refers to the outer row<br/>runs per outer row logically"]
    SQ --> DT["Derived table / inline view<br/>in the FROM clause"]
    SQ --> EX["EXISTS<br/>true or false"]
```

### Q6.1 Employees earning above the company average (scalar subquery)

```sql
SELECT emp_name, salary FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
ORDER BY salary DESC;
```

Average = 1,005,000 / 10 = **100500**.

| emp_name | salary |
|---|---|
| Asha | 200000 |
| Kiran | 125000 |
| Ravi | 120000 |
| Meera | 120000 |
| Priya | 110000 |

### Q6.2 Employees earning above their own department average (correlated subquery)

```sql
SELECT e.emp_name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary) FROM employees x WHERE x.dept_id = e.dept_id);
```

| emp_name | dept_id | salary |
|---|---|---|
| Asha | 20 | 200000 |
| Neha | 10 | 80000 |
| Priya | 30 | 110000 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    O["Outer row: Neha<br/>dept 10, salary 80000"] --> I["Inner query runs for dept 10<br/>AVG = 70000"]
    I --> C{"80000 > 70000 ?"}
    C -->|"Yes"| K["Keep Neha"]
```

Averages: IT 141250 (only Asha above), HR 70000 (Neha above), Sales 83333.33 (Priya above). Rahul has `dept_id = NULL`, so the inner query finds no rows, `AVG` is NULL, and he is not returned.

**Equivalent window version (usually faster):**

```sql
SELECT emp_name, dept_id, salary FROM (
  SELECT emp_name, dept_id, salary, AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
  FROM employees) t
WHERE salary > dept_avg;
```

### Q6.3 Orders larger than the customer's own average order

```sql
SELECT o.order_id, o.customer_id, o.amount
FROM orders o
WHERE o.amount > (SELECT AVG(x.amount) FROM orders x WHERE x.customer_id = o.customer_id);
```

| order_id | customer_id | amount |
|---|---|---|
| 102 | 1 | 700 |
| 104 | 3 | 1200 |
| 109 | 2 | 900 |

Customer averages: Anil 533.33, Bina 600, Chetan 1000, Esha 250.

### Q6.4 IN vs EXISTS

| | IN | EXISTS |
|---|---|---|
| Form | `x IN (list)` | `EXISTS (correlated subquery)` |
| NULL safety | `NOT IN` breaks with NULLs | `NOT EXISTS` is safe |
| Typical use | Small, static lists | Large tables, existence checks |
| Performance | Modern optimisers often rewrite both to the same semi-join plan | Same |

### Q6.5 Derived table (inline view)

```sql
SELECT t.dept_id, t.avg_sal
FROM (SELECT dept_id, AVG(salary) AS avg_sal FROM employees GROUP BY dept_id) t
WHERE t.avg_sal > 80000;
```

Returns dept 20 (141250) and dept 30 (83333.33). Dept `NULL` (Rahul) has average 50000 and is excluded.

---

<a id="7-set-operations"></a>
## 7. Set Operations

Take two result sets: **A = customers who ordered in January**, **B = customers who ordered in February**.

| January orders (customer_id) | February orders (customer_id) |
|---|---|
| 1 (order 101) | 3 (order 104) |
| 1 (order 102) | 1 (order 105) |
| 2 (order 103) | 2 (order 106) |

```sql
-- A
SELECT customer_id FROM orders WHERE EXTRACT(MONTH FROM order_date) = 1
-- B
SELECT customer_id FROM orders WHERE EXTRACT(MONTH FROM order_date) = 2
```

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    A["A (January)<br/>1, 1, 2"]
    B["B (February)<br/>3, 1, 2"]
    A --> UA["A UNION ALL B<br/>1, 1, 2, 3, 1, 2<br/>6 rows, keeps duplicates"]
    B --> UA
    A --> U["A UNION B<br/>1, 2, 3<br/>3 rows, duplicates removed"]
    B --> U
    A --> I["A INTERSECT B<br/>1, 2<br/>in both months"]
    B --> I
    A --> X["B EXCEPT A<br/>3<br/>in February but not January"]
    B --> X
```

| Operator | Result | Meaning |
|---|---|---|
| `UNION ALL` | 1, 1, 2, 3, 1, 2 | Append, keep duplicates (fast) |
| `UNION` | 1, 2, 3 | Append, remove duplicates (needs sort or hash) |
| `INTERSECT` | 1, 2 | Rows in both |
| `EXCEPT` (Oracle: `MINUS`) | February minus January = 3 | Rows in the first not in the second |

**Rules:** same number of columns, compatible types, column names come from the first query. Use `UNION ALL` unless you really need de-duplication.

---

<a id="8-nth-highest-and-top-n"></a>
## 8. Nth Highest and Top-N Queries

The most asked SQL question of all. Salaries sorted: 200000, 125000, 120000, 120000, 110000, 80000, 70000, 70000, 60000, 50000.

### Q8.1 Second highest salary

**Method 1: subquery with MAX**

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Method 2: DENSE_RANK (generalises to Nth)**

```sql
SELECT DISTINCT salary AS second_highest FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM employees) t
WHERE rnk = 2;
```

**Method 3: OFFSET (PostgreSQL / MySQL)**

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
-- Oracle 12c+ : ... ORDER BY salary DESC OFFSET 1 ROW FETCH NEXT 1 ROW ONLY
```

**Method 4: correlated count**

```sql
SELECT DISTINCT salary FROM employees e1
WHERE 1 = (SELECT COUNT(DISTINCT salary) FROM employees e2 WHERE e2.salary > e1.salary);
```

All return **125000**.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Distinct salaries sorted<br/>200000, 125000, 120000,<br/>110000, 80000, 70000,<br/>60000, 50000"] --> B["DENSE_RANK<br/>1, 2, 3, 4, 5, 6, 7, 8"] --> C["Pick rank = N"]
    C --> D["N = 2 gives 125000<br/>N = 3 gives 120000"]
```

For Nth highest, change the number. If fewer than N distinct salaries exist, the result is **no row**; wrap in `SELECT MAX(...)` or use `COALESCE` if the question demands NULL.

### Q8.2 Employees with the 3rd highest salary (ties!)

```sql
SELECT emp_name, salary FROM (
  SELECT emp_name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM employees) t
WHERE rnk = 3;
```

| emp_name | salary |
|---|---|
| Ravi | 120000 |
| Meera | 120000 |

### Q8.3 ROW_NUMBER vs RANK vs DENSE_RANK (must know)

```sql
SELECT emp_name, salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC, emp_name) AS row_num,
  RANK()       OVER (ORDER BY salary DESC)           AS rnk,
  DENSE_RANK() OVER (ORDER BY salary DESC)           AS dense_rnk
FROM employees;
```

| emp_name | salary | row_num | rnk | dense_rnk |
|---|---|---|---|---|
| Asha | 200000 | 1 | 1 | 1 |
| Kiran | 125000 | 2 | 2 | 2 |
| Meera | 120000 | 3 | 3 | 3 |
| Ravi | 120000 | 4 | 3 | 3 |
| Priya | 110000 | 5 | 5 | 4 |
| Neha | 80000 | 6 | 6 | 5 |
| Arjun | 70000 | 7 | 7 | 6 |
| Divya | 70000 | 8 | 7 | 6 |
| Sanjay | 60000 | 9 | 9 | 7 |
| Rahul | 50000 | 10 | 10 | 8 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    T["Two employees tie at 120000"]
    T --> RN["ROW_NUMBER<br/>never ties: 3, 4<br/>next is 5"]
    T --> RK["RANK<br/>tie gets same rank: 3, 3<br/>next skips to 5 (gap)"]
    T --> DR["DENSE_RANK<br/>tie gets same rank: 3, 3<br/>next is 4 (no gap)"]
```

| Function | Ties | Gaps after ties | Use for |
|---|---|---|---|
| `ROW_NUMBER` | Broken arbitrarily (add tie-breaker) | No | Unique ordering, de-duplication, pagination |
| `RANK` | Same rank | Yes | Competition ranking |
| `DENSE_RANK` | Same rank | No | Nth highest value |

### Q8.4 Top 3 earners overall: why the ties matter

| Filter | Rows returned |
|---|---|
| `row_num <= 3` | Asha, Kiran, Meera (Ravi missed even though tied with Meera) |
| `rnk <= 3` | Asha, Kiran, Meera, Ravi (4 rows) |
| `dense_rnk <= 3` | Asha, Kiran, Meera, Ravi (distinct salary levels 1 to 3) |

State your tie assumption in the interview.

### Q8.4b Top-N rows with LIMIT / FETCH / TOP

```sql
SELECT emp_name, salary FROM employees ORDER BY salary DESC FETCH FIRST 3 ROWS ONLY;  -- Oracle 12c+, PostgreSQL 13+
SELECT emp_name, salary FROM employees ORDER BY salary DESC LIMIT 3;                  -- PostgreSQL, MySQL
SELECT TOP 3 emp_name, salary FROM employees ORDER BY salary DESC;                    -- SQL Server
```

### Q8.5 Top 2 salaries in each department

```sql
SELECT dept_name, emp_name, salary FROM (
  SELECT d.dept_name, e.emp_name, e.salary,
         DENSE_RANK() OVER (PARTITION BY e.dept_id ORDER BY e.salary DESC) AS rnk
  FROM employees e JOIN departments d ON d.dept_id = e.dept_id) t
WHERE rnk <= 2
ORDER BY dept_name, salary DESC;
```

| dept_name | emp_name | salary |
|---|---|---|
| HR | Neha | 80000 |
| HR | Sanjay | 60000 |
| IT | Asha | 200000 |
| IT | Kiran | 125000 |
| Sales | Priya | 110000 |
| Sales | Arjun | 70000 |
| Sales | Divya | 70000 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["All rows"] --> B["PARTITION BY dept_id<br/>separate the rows into groups"]
    B --> C["ORDER BY salary DESC inside each group"]
    C --> D["DENSE_RANK restarts at 1 in every group"]
    D --> E["Filter rnk <= 2<br/>Sales shows 3 rows because<br/>Arjun and Divya tie at rank 2"]
```

### Q8.6 Highest paid employee in each department (three ways)

```sql
-- window
SELECT dept_id, emp_name, salary FROM (
  SELECT dept_id, emp_name, salary, RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) r FROM employees) t
WHERE r = 1 AND dept_id IS NOT NULL;

-- correlated subquery
SELECT dept_id, emp_name, salary FROM employees e
WHERE salary = (SELECT MAX(salary) FROM employees x WHERE x.dept_id = e.dept_id);

-- join to aggregate
SELECT e.dept_id, e.emp_name, e.salary FROM employees e
JOIN (SELECT dept_id, MAX(salary) AS mx FROM employees GROUP BY dept_id) m
  ON m.dept_id = e.dept_id AND m.mx = e.salary;
```

| dept_id | emp_name | salary |
|---|---|---|
| 10 | Neha | 80000 |
| 20 | Asha | 200000 |
| 30 | Priya | 110000 |

### Q8.7 Median salary

```sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary FROM employees;
```

Sorted: 50000, 60000, 70000, 70000, **80000, 110000**, 120000, 120000, 125000, 200000. With 10 values the median is the average of the 5th and 6th: (80000 + 110000) / 2 = **95000**. (Works in Oracle and PostgreSQL; SQL Server uses `PERCENTILE_CONT ... OVER`.)

### Q8.8 Latest (and first) order per customer

```sql
SELECT order_id, customer_id, order_date, amount FROM (
  SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
  FROM orders o) t
WHERE rn = 1;
```

| order_id | customer_id | order_date | amount |
|---|---|---|---|
| 105 | 1 | 2026-02-10 | 400 |
| 109 | 2 | 2026-03-18 | 900 |
| 107 | 3 | 2026-03-01 | 800 |
| 108 | 5 | 2026-03-05 | 250 |

Change `DESC` to `ASC` for the first order. Use `ROW_NUMBER` (not `RANK`) when you need exactly one row per group.

---

<a id="9-window-functions"></a>
## 9. Window Functions

A window function calculates across a set of related rows **without collapsing them** (unlike `GROUP BY`).

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    F["function() OVER ("] --> P["PARTITION BY<br/>split into groups"] --> O["ORDER BY<br/>order within group"] --> FR["ROWS / RANGE frame<br/>which neighbouring rows to include"] --> C[")"]
```

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    G["GROUP BY dept<br/>3 rows out (one per dept)<br/>detail is lost"]
    W["Window AVG OVER PARTITION BY dept<br/>10 rows out (one per employee)<br/>detail kept plus dept average beside it"]
```

### Q9.1 Compare each salary with the department average

```sql
SELECT emp_name, dept_id, salary,
       AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg,
       salary - AVG(salary) OVER (PARTITION BY dept_id) AS diff
FROM employees WHERE dept_id IS NOT NULL
ORDER BY dept_id, salary DESC;
```

| emp_name | dept_id | salary | dept_avg | diff |
|---|---|---|---|---|
| Neha | 10 | 80000 | 70000.00 | 10000.00 |
| Sanjay | 10 | 60000 | 70000.00 | -10000.00 |
| Asha | 20 | 200000 | 141250.00 | 58750.00 |
| Kiran | 20 | 125000 | 141250.00 | -16250.00 |
| Ravi | 20 | 120000 | 141250.00 | -21250.00 |
| Meera | 20 | 120000 | 141250.00 | -21250.00 |
| Priya | 30 | 110000 | 83333.33 | 26666.67 |
| Arjun | 30 | 70000 | 83333.33 | -13333.33 |
| Divya | 30 | 70000 | 83333.33 | -13333.33 |

### Q9.2 Running total (cumulative sum)

```sql
SELECT order_id, order_date, amount,
       SUM(amount) OVER (ORDER BY order_date, order_id) AS running_total
FROM orders;
```

| order_id | order_date | amount | running_total |
|---|---|---|---|
| 101 | 2026-01-05 | 500 | 500 |
| 102 | 2026-01-20 | 700 | 1200 |
| 103 | 2026-01-22 | 300 | 1500 |
| 104 | 2026-02-03 | 1200 | 2700 |
| 105 | 2026-02-10 | 400 | 3100 |
| 106 | 2026-02-15 | 600 | 3700 |
| 107 | 2026-03-01 | 800 | 4500 |
| 108 | 2026-03-05 | 250 | 4750 |
| 109 | 2026-03-18 | 900 | 5650 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    R1["row 101<br/>500"] --> T1["total 500"]
    R2["row 102<br/>700"] --> T2["total 500+700 = 1200"]
    R3["row 103<br/>300"] --> T3["total 1200+300 = 1500"]
    T1 --> T2 --> T3
```

The default frame with `ORDER BY` is "from the first row up to the current row". Add a deterministic tie-breaker (`order_id`) so equal dates do not produce unpredictable totals.

**Running total per customer (restart for each customer)**

```sql
SELECT customer_id, order_id, amount,
       SUM(amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS cust_running
FROM orders ORDER BY customer_id, order_date;
```

| customer_id | order_id | amount | cust_running |
|---|---|---|---|
| 1 | 101 | 500 | 500 |
| 1 | 102 | 700 | 1200 |
| 1 | 105 | 400 | 1600 |
| 2 | 103 | 300 | 300 |
| 2 | 106 | 600 | 900 |
| 2 | 109 | 900 | 1800 |
| 3 | 104 | 1200 | 1200 |
| 3 | 107 | 800 | 2000 |
| 5 | 108 | 250 | 250 |

### Q9.3 LAG and LEAD: month-over-month growth

```sql
WITH m AS (
  SELECT EXTRACT(MONTH FROM order_date) AS mth, SUM(amount) AS sales
  FROM orders GROUP BY EXTRACT(MONTH FROM order_date))
SELECT mth, sales,
       LAG(sales) OVER (ORDER BY mth) AS prev_sales,
       ROUND(100.0 * (sales - LAG(sales) OVER (ORDER BY mth)) / LAG(sales) OVER (ORDER BY mth), 2) AS growth_pct
FROM m;
```

| mth | sales | prev_sales | growth_pct |
|---|---|---|---|
| 1 | 1500 | NULL | NULL |
| 2 | 2200 | 1500 | 46.67 |
| 3 | 1950 | 2200 | -11.36 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    J["Jan 1500"] -->|"LAG gives Jan to Feb row"| F["Feb 2200<br/>growth +46.67 percent"]
    F -->|"LAG gives Feb to Mar row"| M["Mar 1950<br/>growth -11.36 percent"]
```

`LAG(col, n, default)` looks back n rows, `LEAD` looks forward. The first row has no previous row, so you get `NULL` unless you give a default.

### Q9.4 Moving average of the last 3 orders

```sql
SELECT order_id, amount,
       ROUND(AVG(amount) OVER (ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 2) AS moving_avg_3
FROM orders;
```

| order_id | amount | moving_avg_3 |
|---|---|---|
| 101 | 500 | 500.00 |
| 102 | 700 | 600.00 |
| 103 | 300 | 500.00 |
| 104 | 1200 | 733.33 |
| 105 | 400 | 633.33 |
| 106 | 600 | 733.33 |
| 107 | 800 | 600.00 |
| 108 | 250 | 550.00 |
| 109 | 900 | 650.00 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Frame for row 104<br/>rows 102, 103, 104<br/>700, 300, 1200"] --> B["Average = 2200 / 3 = 733.33"]
```

### Q9.5 NTILE: split into quartiles by salary

```sql
SELECT emp_name, salary, NTILE(4) OVER (ORDER BY salary DESC, emp_name) AS quartile FROM employees;
```

| quartile | employees |
|---|---|
| 1 | Asha, Kiran, Meera |
| 2 | Ravi, Priya, Neha |
| 3 | Arjun, Divya |
| 4 | Sanjay, Rahul |

Ten rows into four buckets: sizes 3, 3, 2, 2 (the extra rows go to the first buckets).

### Q9.6 FIRST_VALUE / LAST_VALUE: name of the top earner next to each employee

```sql
SELECT emp_name, dept_id, salary,
       FIRST_VALUE(emp_name) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS top_earner
FROM employees WHERE dept_id IS NOT NULL;
```

Each IT row shows Asha, each HR row Neha, each Sales row Priya. (For `LAST_VALUE` you must widen the frame with `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, otherwise it returns the current row.)

### Q9.7 Quick reference of window functions

| Group | Functions |
|---|---|
| Ranking | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `PERCENT_RANK`, `CUME_DIST` |
| Value | `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE` |
| Aggregate as window | `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` with `OVER (...)` |

Window functions are allowed only in `SELECT` and `ORDER BY`. To filter on them, wrap the query in a subquery or CTE (Snowflake and Teradata also have `QUALIFY`).

---

<a id="10-ctes-and-recursive-queries"></a>
## 10. CTEs and Recursive Queries

### Q10.1 CTE for readability

```sql
WITH dept_avg AS (
  SELECT dept_id, AVG(salary) AS avg_sal FROM employees GROUP BY dept_id)
SELECT e.emp_name, e.salary, a.avg_sal
FROM employees e JOIN dept_avg a ON a.dept_id = e.dept_id
WHERE e.salary > a.avg_sal;
```

Returns Asha, Neha, Priya (same as Q6.2). A CTE names an intermediate result so the main query reads top-down. You can chain several CTEs.

### Q10.2 Recursive CTE: organisation hierarchy

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Anchor member<br/>start rows<br/>(manager_id IS NULL)"] --> R["Recursive member<br/>join employees to previous result<br/>(e.manager_id = o.emp_id)"]
    R --> U["UNION ALL accumulates rows"]
    U --> R
    R --> S["Stops when the recursive step<br/>returns no new rows"]
```

```sql
WITH RECURSIVE org AS (
  SELECT emp_id, emp_name, 1 AS lvl, CAST(emp_name AS VARCHAR(200)) AS path
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.emp_id, e.emp_name, o.lvl + 1, o.path || ' > ' || e.emp_name
  FROM employees e JOIN org o ON e.manager_id = o.emp_id)
SELECT lvl, path FROM org ORDER BY path;
```

| lvl | path |
|---|---|
| 1 | Asha |
| 2 | Asha > Meera |
| 2 | Asha > Neha |
| 3 | Asha > Neha > Sanjay |
| 2 | Asha > Priya |
| 3 | Asha > Priya > Arjun |
| 3 | Asha > Priya > Divya |
| 2 | Asha > Rahul |
| 2 | Asha > Ravi |
| 3 | Asha > Ravi > Kiran |

Iteration trace:

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    I0["Iteration 0 (anchor)<br/>Asha, level 1"] --> I1["Iteration 1<br/>Ravi, Meera, Neha, Priya, Rahul<br/>level 2"]
    I1 --> I2["Iteration 2<br/>Kiran, Sanjay, Arjun, Divya<br/>level 3"]
    I2 --> I3["Iteration 3<br/>no new rows, stop"]
```

**Dialects:** PostgreSQL and MySQL need the `RECURSIVE` keyword. Oracle (11gR2+) and SQL Server omit it; Oracle also has `CONNECT BY PRIOR emp_id = manager_id START WITH manager_id IS NULL` with `LEVEL` and `SYS_CONNECT_BY_PATH`. SQL Server concatenates with `+`. Guard against cycles (`CYCLE` clause, depth limit).

### Q10.3 Generate a number series

```sql
WITH RECURSIVE n(i) AS (SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 5)
SELECT i FROM n;
```

Returns 1, 2, 3, 4, 5. Handy for building calendars or finding missing values. (PostgreSQL also has `generate_series`; Oracle can use `CONNECT BY LEVEL <= 5`.)

---

<a id="11-duplicates"></a>
## 11. Duplicates

### Q11.1 Find duplicate emails

```sql
SELECT email, COUNT(*) AS cnt
FROM contacts
GROUP BY email
HAVING COUNT(*) > 1;
```

| email | cnt |
|---|---|
| a@x.com | 3 |
| b@x.com | 2 |

### Q11.2 Show the duplicate rows with their position

```sql
SELECT id, email, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn FROM contacts;
```

| id | email | rn |
|---|---|---|
| 1 | a@x.com | 1 |
| 3 | a@x.com | 2 |
| 6 | a@x.com | 3 |
| 2 | b@x.com | 1 |
| 5 | b@x.com | 2 |
| 4 | c@x.com | 1 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["a@x.com<br/>ids 1, 3, 6"] --> A1["keep id 1 (rn 1)<br/>delete ids 3, 6"]
    B["b@x.com<br/>ids 2, 5"] --> B1["keep id 2<br/>delete id 5"]
    C["c@x.com<br/>id 4"] --> C1["keep id 4"]
```

### Q11.3 Delete duplicates, keep the lowest id

```sql
-- portable (works in Oracle, PostgreSQL, SQL Server, MySQL 8 with a derived table)
DELETE FROM contacts
WHERE id NOT IN (SELECT MIN(id) FROM contacts GROUP BY email);

-- PostgreSQL self-join delete
DELETE FROM contacts a USING contacts b WHERE a.email = b.email AND a.id > b.id;

-- Oracle, when there is no unique id column
DELETE FROM contacts WHERE ROWID NOT IN (SELECT MIN(ROWID) FROM contacts GROUP BY email);
```

Rows deleted: ids 3, 5, 6. Remaining: ids 1, 2, 4.

> Always run the `SELECT` version first, wrap the delete in a transaction, and check the row count before `COMMIT`.

### Q11.4 Duplicate values in a numeric column

```sql
SELECT salary, COUNT(*) FROM employees GROUP BY salary HAVING COUNT(*) > 1;
```

| salary | count |
|---|---|
| 120000 | 2 |
| 70000 | 2 |

### Q11.5 Remove duplicates from the result only

```sql
SELECT DISTINCT email FROM contacts;          -- a@x.com, b@x.com, c@x.com
```

`DISTINCT` de-duplicates the output; it does not delete anything.

---

<a id="12-gaps-and-islands"></a>
## 12. Gaps and Islands

### Q12.1 Longest login streak (consecutive days)

Data: 03-01, 03-02, 03-03, 03-05, 03-06, 03-09.

**Trick:** subtract the row number (in days) from the date. Consecutive dates give the **same** result.

| login_date | row_number | login_date minus row_number days | group |
|---|---|---|---|
| 2026-03-01 | 1 | 2026-02-28 | A |
| 2026-03-02 | 2 | 2026-02-28 | A |
| 2026-03-03 | 3 | 2026-02-28 | A |
| 2026-03-05 | 4 | 2026-03-01 | B |
| 2026-03-06 | 5 | 2026-03-01 | B |
| 2026-03-09 | 6 | 2026-03-03 | C |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    D["Dates in order"] --> RN["Add ROW_NUMBER"]
    RN --> SUB["date minus row_number"]
    SUB --> GRP["Same value means<br/>same consecutive run (island)"]
    GRP --> AGG["GROUP BY that value<br/>MIN date, MAX date, COUNT"]
```

```sql
WITH x AS (
  SELECT user_id, login_date,
         login_date - CAST(ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date) AS INT) AS grp
  FROM (SELECT DISTINCT user_id, login_date FROM logins) d)
SELECT user_id, MIN(login_date) AS streak_start, MAX(login_date) AS streak_end, COUNT(*) AS days
FROM x GROUP BY user_id, grp
ORDER BY days DESC;
```

| user_id | streak_start | streak_end | days |
|---|---|---|---|
| 1 | 2026-03-01 | 2026-03-03 | 3 |
| 1 | 2026-03-05 | 2026-03-06 | 2 |
| 1 | 2026-03-09 | 2026-03-09 | 1 |

Longest streak = 3 days. (`date - integer` works in PostgreSQL and Oracle; SQL Server uses `DATEADD(day, -rn, login_date)`.) De-duplicate dates first if a user can log in several times a day.

### Q12.2 Find missing invoice numbers (gaps)

Existing: 1001, 1002, 1003, 1005, 1006, 1009.

```sql
SELECT invoice_no + 1 AS gap_start, next_no - 1 AS gap_end FROM (
  SELECT invoice_no, LEAD(invoice_no) OVER (ORDER BY invoice_no) AS next_no FROM invoices) t
WHERE next_no - invoice_no > 1;
```

| invoice_no | next_no | next_no - invoice_no |
|---|---|---|
| 1001 | 1002 | 1 |
| 1002 | 1003 | 1 |
| 1003 | 1005 | **2** (gap) |
| 1005 | 1006 | 1 |
| 1006 | 1009 | **3** (gap) |
| 1009 | NULL | NULL |

| gap_start | gap_end |
|---|---|
| 1004 | 1004 |
| 1007 | 1008 |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["1001"] --> B["1002"] --> C["1003"] --> G1["missing 1004"] --> D["1005"] --> E["1006"] --> G2["missing 1007, 1008"] --> F["1009"]
```

### Q12.3 Employees hired in consecutive years or three-in-a-row problems

Same technique: compute a group key by subtracting `ROW_NUMBER()` from a numeric sequence (year, id, day number) and aggregate by that key.

---

<a id="13-date-and-time-queries"></a>
## 13. Date and Time Queries

### Q13.1 Monthly sales and year-to-date

```sql
SELECT EXTRACT(MONTH FROM order_date) AS mth,
       SUM(amount) AS month_sales,
       SUM(SUM(amount)) OVER (ORDER BY EXTRACT(MONTH FROM order_date)) AS ytd_sales
FROM orders GROUP BY EXTRACT(MONTH FROM order_date);
```

| mth | month_sales | ytd_sales |
|---|---|---|
| 1 | 1500 | 1500 |
| 2 | 2200 | 3700 |
| 3 | 1950 | 5650 |

### Q13.2 Date arithmetic cheat sheet

| Task | PostgreSQL | Oracle | SQL Server |
|---|---|---|---|
| Today | `CURRENT_DATE` | `TRUNC(SYSDATE)` | `CAST(GETDATE() AS DATE)` |
| Add 7 days | `d + INTERVAL '7 days'` | `d + 7` | `DATEADD(day, 7, d)` |
| Add 1 month | `d + INTERVAL '1 month'` | `ADD_MONTHS(d, 1)` | `DATEADD(month, 1, d)` |
| Difference in days | `d2 - d1` | `d2 - d1` | `DATEDIFF(day, d1, d2)` |
| Month start | `DATE_TRUNC('month', d)` | `TRUNC(d, 'MM')` | `DATEFROMPARTS(YEAR(d), MONTH(d), 1)` |
| Month end | `(DATE_TRUNC('month', d) + INTERVAL '1 month - 1 day')` | `LAST_DAY(d)` | `EOMONTH(d)` |
| Year / month part | `EXTRACT(YEAR FROM d)` | `EXTRACT(YEAR FROM d)` | `YEAR(d)` |
| Format as text | `TO_CHAR(d, 'YYYY-MM')` | `TO_CHAR(d, 'YYYY-MM')` | `FORMAT(d, 'yyyy-MM')` |

### Q13.3 Filter a date range correctly (index-friendly)

```sql
-- Good: half-open range, can use an index on order_date
WHERE order_date >= DATE '2026-02-01' AND order_date < DATE '2026-03-01'

-- Bad: function on the column prevents index use
WHERE EXTRACT(MONTH FROM order_date) = 2
```

Returns orders 104, 105, 106. A half-open range (`>=` start, `<` next start) also works correctly for timestamps.

### Q13.4 Employees' tenure

```sql
-- PostgreSQL
SELECT emp_name, EXTRACT(YEAR FROM AGE(CURRENT_DATE, hire_date)) AS years FROM employees;
-- Oracle
SELECT emp_name, TRUNC(MONTHS_BETWEEN(SYSDATE, hire_date) / 12) AS years FROM employees;
```

### Q13.5 Customers who ordered in consecutive months

Compute distinct (customer, month) pairs, then use `LAG(month)` per customer and check `month - previous_month = 1`. From the data: Anil (Jan, Feb), Chetan (Feb, Mar), Bina (Jan, Feb, Mar) all have consecutive months; Esha only has March.

---

<a id="14-string-queries"></a>
## 14. String Queries

| Task | Query (PostgreSQL / Oracle) | Example result |
|---|---|---|
| Length | `LENGTH('banana')` | 6 |
| Upper / lower | `UPPER('asha')`, `LOWER('ASHA')` | ASHA, asha |
| Substring | `SUBSTR('banana', 2, 3)` | ana |
| Position | `INSTR('asha@corp.com', '@')` (Oracle), `POSITION('@' IN 'asha@corp.com')` (PostgreSQL) | 5 |
| Replace | `REPLACE('banana', 'a', 'o')` | bonono |
| Trim | `TRIM('  hi  ')` | hi |
| Concatenate | `'Asha' \|\| ' ' \|\| 'K'` (SQL Server: `+` or `CONCAT`) | Asha K |
| Pad | `LPAD('7', 3, '0')` | 007 |
| Initial caps | `INITCAP('asha kumar')` | Asha Kumar |

### Q14.1 Extract the domain from an email

```sql
SELECT SUBSTR(email, INSTR(email, '@') + 1) AS domain FROM (SELECT 'asha@corp.com' AS email FROM dual);  -- Oracle
SELECT SUBSTRING('asha@corp.com' FROM POSITION('@' IN 'asha@corp.com') + 1) AS domain;                   -- PostgreSQL
```

Result: `corp.com`.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S["asha@corp.com"] --> P["find position of @ = 5"] --> E["take everything from position 6"] --> R["corp.com"]
```

### Q14.2 Count occurrences of a character

```sql
SELECT LENGTH('banana') - LENGTH(REPLACE('banana', 'a', '')) AS a_count;
```

Length 6, after removing every `a` the length is 3, so the answer is **3**.

### Q14.3 Reverse a string / check palindrome

```sql
SELECT REVERSE('madam');                                        -- PostgreSQL, SQL Server, MySQL: madam
SELECT CASE WHEN 'madam' = REVERSE('madam') THEN 'Palindrome' ELSE 'No' END;
```

Oracle has no built-in `REVERSE`; use `REVERSE` via `UTL_I18N`-free approaches such as a recursive query, or `SELECT REVERSE(...)` in some editions. Know the logic: compare the string with its reverse.

### Q14.4 Split a comma-separated list into rows

```sql
-- PostgreSQL
SELECT UNNEST(STRING_TO_ARRAY('a,b,c', ',')) AS item;
-- SQL Server 2016+
SELECT value FROM STRING_SPLIT('a,b,c', ',');
-- Oracle
SELECT REGEXP_SUBSTR('a,b,c', '[^,]+', 1, LEVEL) AS item FROM dual CONNECT BY LEVEL <= REGEXP_COUNT('a,b,c', ',') + 1;
```

All return three rows: a, b, c. The reverse (rows to a list) is `STRING_AGG(item, ',')` in PostgreSQL and SQL Server, and `LISTAGG(item, ',') WITHIN GROUP (ORDER BY item)` in Oracle.

### Q14.5 Employees per department as a comma-separated list

```sql
SELECT d.dept_name, STRING_AGG(e.emp_name, ', ' ORDER BY e.emp_name) AS members     -- PostgreSQL
FROM departments d JOIN employees e ON e.dept_id = d.dept_id GROUP BY d.dept_name;
```

| dept_name | members |
|---|---|
| HR | Neha, Sanjay |
| IT | Asha, Kiran, Meera, Ravi |
| Sales | Arjun, Divya, Priya |

---

<a id="15-dml"></a>
## 15. DML

### Q15.1 INSERT ... SELECT, UPDATE with subquery, DELETE

```sql
INSERT INTO emp_archive SELECT * FROM employees WHERE hire_date < DATE '2018-01-01';

-- 10 percent raise for IT (run inside a transaction first)
UPDATE employees SET salary = salary * 1.10
WHERE dept_id = (SELECT dept_id FROM departments WHERE dept_name = 'IT');
```

IT salaries after the update: Asha 220000, Kiran 137500, Ravi 132000, Meera 132000.

```sql
DELETE FROM employees WHERE dept_id IS NULL;     -- removes Rahul
```

Safe habit:

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["BEGIN transaction"] --> B["Run SELECT with the same WHERE<br/>check the rows"] --> C["Run UPDATE or DELETE"] --> D["Check rows affected"] --> E{"As expected?"}
    E -->|"Yes"| F["COMMIT"]
    E -->|"No"| G["ROLLBACK"]
```

### Q15.2 MERGE (upsert)

`products` has Pen, Book (50), Bag. `product_staging` has Book (55) and Cap (80).

```sql
MERGE INTO products t
USING product_staging s ON (t.product_id = s.product_id)
WHEN MATCHED THEN UPDATE SET t.price = s.price
WHEN NOT MATCHED THEN INSERT (product_id, product_name, price) VALUES (s.product_id, s.product_name, s.price);
```

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    S["staging rows"] --> M{"Match on product_id?"}
    M -->|"Yes: Book id 2"| U["UPDATE price 50 to 55"]
    M -->|"No: Cap id 4"| I["INSERT Cap 80"]
```

| product_id | product_name | price |
|---|---|---|
| 1 | Pen | 10 |
| 2 | Book | 55 |
| 3 | Bag | 300 |
| 4 | Cap | 80 |

PostgreSQL supports `MERGE` from version 15; older versions use `INSERT ... ON CONFLICT (product_id) DO UPDATE`. MySQL uses `INSERT ... ON DUPLICATE KEY UPDATE`.

### Q15.3 DELETE vs TRUNCATE vs DROP

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    X["Remove data"]
    X --> DEL["DELETE<br/>DML, row by row, WHERE allowed,<br/>logged, can ROLLBACK,<br/>fires triggers, table and structure remain"]
    X --> TRU["TRUNCATE<br/>DDL, removes all rows quickly,<br/>minimal logging, no WHERE,<br/>resets identity, rollback depends on the DBMS"]
    X --> DRP["DROP<br/>DDL, removes table structure and data,<br/>indexes and constraints too"]
```

In Oracle, `TRUNCATE` and `DROP` are DDL and auto-commit. In PostgreSQL and SQL Server, `TRUNCATE` can be rolled back inside a transaction.

---

<a id="16-relational-division"></a>
## 16. Relational Division ("for every / for all")

### Q16.1 Customers who ordered in every month

Distinct months per customer: Anil 2 (Jan, Feb), Bina 3, Chetan 2 (Feb, Mar), Esha 1 (Mar). Total months in the data: 3.

```sql
SELECT c.customer_name
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_name
HAVING COUNT(DISTINCT EXTRACT(MONTH FROM o.order_date)) =
       (SELECT COUNT(DISTINCT EXTRACT(MONTH FROM order_date)) FROM orders);
```

| customer_name |
|---|
| Bina |

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Count distinct months<br/>per customer"] --> B["Anil 2, Bina 3,<br/>Chetan 2, Esha 1"]
    C["Count all months<br/>in the data = 3"] --> D{"Equal?"}
    B --> D
    D -->|"Bina only"| E["Result: Bina"]
```

The same pattern answers "students who took all courses", "products bought by every customer", and "employees who worked on all projects".

### Q16.2 Customers who bought on at least 3 different orders

```sql
SELECT customer_id FROM orders GROUP BY customer_id HAVING COUNT(*) >= 3;
```

Returns customers 1 (Anil) and 2 (Bina).

---

<a id="17-writing-fast-sql"></a>
## 17. Writing Fast SQL: Common Mistakes

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Slow query"] --> B["Get the execution plan"] --> C["Compare estimated vs actual rows"] --> D["Fix: predicates, indexes,<br/>statistics, rewrite"] --> E["Re-test and compare timing"]
    E --> A
```

| Mistake | Why it hurts | Better |
|---|---|---|
| `WHERE UPPER(name) = 'ASHA'` | Function on the column blocks the normal index | Function-based index, or compare to stored normalised value |
| `WHERE EXTRACT(YEAR FROM d) = 2026` | Same | `d >= DATE '2026-01-01' AND d < DATE '2027-01-01'` |
| `WHERE name LIKE '%ash'` | Leading wildcard cannot use a B-tree | Trigram or full-text index, or redesign |
| `SELECT *` | Extra I/O, blocks covering indexes, breaks on schema change | List only needed columns |
| `NOT IN (subquery with NULLs)` | Wrong results and poor plans | `NOT EXISTS` |
| `OR` across different columns | May force a scan | `UNION ALL` of two indexed queries |
| Implicit type conversion (`WHERE varchar_col = 123`) | Converts the column, skips index | Compare same types |
| `DISTINCT` to hide a bad join | Hides duplicate-producing join, adds sort | Fix the join or use `EXISTS` |
| Row-by-row loops (cursor) | Slow-by-slow | Set-based SQL, bulk operations |
| `OFFSET 100000` pagination | Reads and discards 100000 rows | Keyset pagination (`WHERE id > last_id ORDER BY id LIMIT n`) |
| Missing index on a join or foreign key column | Full scans, lock escalation | Index the join keys |
| Stale statistics | Optimizer chooses a bad plan | Refresh statistics |

**Index basics in one picture**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TB
    Q["WHERE dept_id = 20 AND salary > 100000"] --> I{"Index available?"}
    I -->|"No"| FS["Full table scan<br/>read every row"]
    I -->|"Yes: index on dept_id, salary"| IS["Index range scan<br/>jump to dept 20,<br/>read salaries in order,<br/>fetch only matching rows"]
```

Composite index column order: equality columns first, then range column, then sort columns.

---

<a id="18-dialect-differences"></a>
## 18. Dialect Differences

| Feature | PostgreSQL | Oracle | SQL Server | MySQL |
|---|---|---|---|---|
| Limit rows | `LIMIT n` or `FETCH FIRST n ROWS ONLY` | `FETCH FIRST n ROWS ONLY` (12c+), `ROWNUM` | `TOP n`, `OFFSET FETCH` | `LIMIT n` |
| Concatenate | `\|\|`, `CONCAT` | `\|\|`, `CONCAT` (two args) | `+`, `CONCAT` | `CONCAT` |
| Null replace | `COALESCE` | `NVL`, `COALESCE` | `ISNULL`, `COALESCE` | `IFNULL`, `COALESCE` |
| Empty string | Distinct from NULL | **Same as NULL** | Distinct from NULL | Distinct from NULL |
| Current date | `CURRENT_DATE`, `NOW()` | `SYSDATE`, `SYSTIMESTAMP` | `GETDATE()` | `CURDATE()`, `NOW()` |
| Dummy table | not needed | `FROM dual` | not needed | not needed (optional) |
| Auto number | `GENERATED ... AS IDENTITY`, `SERIAL` | Identity (12c+), sequences | `IDENTITY(1,1)` | `AUTO_INCREMENT` |
| Set difference | `EXCEPT` | `MINUS` | `EXCEPT` | `EXCEPT` (8.0.31+) |
| Recursive CTE | `WITH RECURSIVE` | `WITH` (or `CONNECT BY`) | `WITH` | `WITH RECURSIVE` |
| String aggregate | `STRING_AGG` | `LISTAGG` | `STRING_AGG` | `GROUP_CONCAT` |
| Upsert | `INSERT ... ON CONFLICT`, `MERGE` (15+) | `MERGE` | `MERGE` | `ON DUPLICATE KEY UPDATE` |
| Pivot | `CASE`, `crosstab` extension | `PIVOT` | `PIVOT` | `CASE` |
| Row identifier | `ctid` | `ROWID` | none (use key) | none |
| Transactions for DDL | DDL is transactional | DDL auto-commits | DDL transactional | DDL auto-commits |
| Alias in `WHERE` | Not allowed | Not allowed | Not allowed | Not allowed |

---

<a id="19-concept-questions"></a>
## 19. Concept Questions Asked Along with Queries

| Question | Short answer |
|---|---|
| WHERE vs HAVING | WHERE filters rows before grouping, HAVING filters groups after |
| UNION vs UNION ALL | UNION removes duplicates (sort or hash), UNION ALL keeps them and is faster |
| DELETE vs TRUNCATE vs DROP | Row-by-row logged DML / fast DDL that empties the table / removes the table |
| INNER vs LEFT JOIN | Matched rows only / all left rows plus matches |
| RANK vs DENSE_RANK vs ROW_NUMBER | Gaps after ties / no gaps / always unique |
| IN vs EXISTS | List membership vs existence test, `NOT EXISTS` is NULL-safe |
| Primary key vs unique key | PK: one per table, not null, identifies row. Unique: many allowed, one NULL (Oracle, PostgreSQL) or several depending on DBMS |
| Primary key vs foreign key | Identifies a row / references another table's key |
| Clustered vs non-clustered index | Table rows stored in index order (SQL Server clustered) vs separate structure with pointers. Oracle: index-organised table vs heap |
| View vs materialised view | Stored query (always fresh) vs stored result (refreshed, faster reads) |
| CTE vs temp table vs subquery | CTE: readable, one statement. Temp table: reusable and indexable. Subquery: inline |
| Stored procedure vs function | Procedure performs actions and may return many outputs, function returns a value and can be used inside SQL |
| Trigger | Code that runs automatically on INSERT/UPDATE/DELETE |
| Normalisation | Organising tables to reduce redundancy (1NF, 2NF, 3NF) |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Cursor | Row-by-row processing handle, avoid when set-based SQL works |
| Transaction isolation levels | Read uncommitted, read committed, repeatable read, serializable |
| NULL vs 0 vs empty string | NULL is unknown, 0 is a number, empty string is text (NULL in Oracle) |
| `COUNT(*)` vs `COUNT(col)` | Rows vs non-null values |
| Delete duplicate rows | `ROW_NUMBER` partition and delete rn > 1, or keep `MIN(id)` |

---

<a id="20-practice-questions"></a>
## 20. 50 Practice Questions (use the sample dataset)

### Easy (warm-up)

1. List employees in IT earning more than 100000.
2. Show employees hired after 2020-01-01, newest first.
3. Count employees per department.
4. Find the total and average order amount.
5. List customers from Pune or Mumbai.
6. Show employees whose name ends with `a`.
7. Show orders placed in February.
8. Show the lowest and highest salary.
9. List distinct cities.
10. Show employees with no manager.

### Medium

11. Second highest salary.
12. Customers with no orders.
13. Departments with no employees.
14. Employee and manager name (self join).
15. Departments with average salary above 80000.
16. Customers whose total spend exceeds 1500.
17. Employees earning more than their department average.
18. Orders above the customer's own average.
19. Monthly sales totals.
20. Find duplicate emails in `contacts`.
21. Total sales per city and per month (pivot).
22. Employees hired in the same year as another employee (self join or window).
23. Top 2 highest paid per department.
24. Latest order for each customer.
25. Customers who ordered in January but not in February.
26. Count of employees under each manager.
27. Employees whose salary equals the maximum in their department.
28. Percentage share of each customer's total in overall sales.
29. Employees whose salary is above the overall average but below the department maximum.
30. Show each department with its highest and lowest earner names.

### Hard

31. Nth highest salary for any N (parameterised).
32. Running total of sales per customer.
33. Month-over-month growth percentage.
34. Longest login streak per user.
35. Find missing invoice numbers (gaps).
36. Full org tree with levels and path (recursive).
37. Customers who ordered in every month.
38. Delete duplicates keeping the earliest record.
39. Median salary per department.
40. Moving average of the last 3 orders.
41. Employees who earn more than all employees in the HR department.
42. Pairs of employees in the same department earning the same salary (no mirrored pairs).
43. Departments where every employee earns at least 70000.
44. Cumulative percentage (Pareto) of customer sales: smallest set of customers making 80 percent of revenue.
45. Customers whose order amounts increased every time (strictly increasing sequence).
46. Rows to columns and columns to rows (pivot and unpivot).
47. Hierarchy: total salary of a manager's whole subtree.
48. Sessionise events: start a new session after a gap of more than 30 minutes (use `LAG` and a running sum of flags).
49. Find the employee with the second highest salary in each department (handle departments with fewer than 2 distinct salaries).
50. Compare two tables and list rows that exist in only one (full outer join or `EXCEPT` both ways).

**Hints for pattern spotting**

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart TD
    Q{"What does the question say?"}
    Q -->|"highest, top N, Nth"| W1["DENSE_RANK or ROW_NUMBER<br/>with PARTITION BY if per group"]
    Q -->|"not in, without, never"| W2["NOT EXISTS or LEFT JOIN IS NULL"]
    Q -->|"more than average, compared to group"| W3["Correlated subquery or AVG OVER"]
    Q -->|"previous, next, change, growth"| W4["LAG and LEAD"]
    Q -->|"cumulative, running, moving"| W5["SUM OVER with ORDER BY and frame"]
    Q -->|"consecutive, streak, gap"| W6["Value minus ROW_NUMBER, or LEAD"]
    Q -->|"every, all, both"| W7["GROUP BY HAVING COUNT DISTINCT equals total"]
    Q -->|"hierarchy, manager chain, levels"| W8["Recursive CTE or CONNECT BY"]
    Q -->|"duplicate"| W9["GROUP BY HAVING, ROW_NUMBER"]
    Q -->|"rows to columns"| W10["CASE with aggregate, PIVOT"]
```

---

<a id="21-pattern-cheat-sheet"></a>
## 21. Pattern Cheat Sheet

### 21.1 Templates

```sql
-- Nth highest value
SELECT DISTINCT salary FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) r FROM employees) t WHERE r = :n;

-- Top N per group
SELECT * FROM (SELECT t.*, ROW_NUMBER() OVER (PARTITION BY grp ORDER BY metric DESC) rn FROM t) x WHERE rn <= :n;

-- Anti join
SELECT a.* FROM a WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.key = a.key);

-- Delete duplicates (keep min id)
DELETE FROM t WHERE id NOT IN (SELECT MIN(id) FROM t GROUP BY dup_col);

-- Running total
SUM(x) OVER (PARTITION BY g ORDER BY d ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)

-- Previous value / growth
LAG(x) OVER (ORDER BY d)

-- Islands
d - ROW_NUMBER() OVER (ORDER BY d)       -- same value inside one consecutive run

-- For all
GROUP BY k HAVING COUNT(DISTINCT item) = (SELECT COUNT(DISTINCT item) FROM t)
```

### 21.2 Checklist Before You Answer in an Interview

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A["Ties?<br/>RANK or DENSE_RANK or ROW_NUMBER"] --> B["NULLs?<br/>IS NULL, COALESCE, NOT IN trap"]
    B --> C["Empty groups?<br/>LEFT JOIN, COUNT(col)"]
    C --> D["Duplicates?<br/>DISTINCT or fix the join"]
    D --> E["Which dialect?<br/>LIMIT, TOP, FETCH, MINUS"]
    E --> F["Performance?<br/>index, SARGable filter, plan"]
```

### 21.3 Where to Practise Online

| Site | What it is good for |
|---|---|
| DB Fiddle, SQL Fiddle, SQLite online | Run these scripts instantly in the browser |
| Oracle Live SQL | Free Oracle SQL and PL/SQL practice |
| pgexercises.com | PostgreSQL practice with a guided dataset |
| LeetCode, HackerRank, StrataScratch, DataLemur | Interview-style problems |
| SQLBolt, Mode SQL tutorial | Beginner step-by-step lessons |
| Docker (`postgres`, `gvenzl/oracle-free`) | Your own local PostgreSQL or Oracle for the create script above |

---

### Suggested Next Files

Deeper dives you can request: **advanced window functions (frames, RANGE vs ROWS)**, **Oracle-specific SQL (hierarchical queries, analytic functions, MODEL, PIVOT)**, **query tuning with execution plans (worked examples)**, **PL/SQL interview questions with examples**, **SQL for data engineering (Spark SQL and Delta `MERGE`)**, or **a mock SQL interview with timed questions**.

*Notes: Results were calculated by hand from the sample data; run the create script and queries to confirm them in your own database. Syntax differs across database versions, so check the documentation of the version you use.*
