# Top 50 SQL Window Function Patterns: Master Lab

## How to Use This Lab

Welcome to the ultimate SQL Window Functions mastery lab. This document is designed for active learning, memorization, and interview prep.

1. **Set up the sandbox:** Run the provided schema and seed data in your PostgreSQL 15+ environment.

2. **Follow the roadmap:** We will tackle these 50 patterns grouped by logical families, treating identical concepts as a single lesson with variations.

3. **Practice:** Every pattern includes a diagram, a working query, variations, and 3 levels of practice problems (with hidden answers).

## 1. The 50 Patterns (Transcription)

Here are the exact 50 SQL problems and their best window functions:

| \# | SQL Problem | Best Window Function | 
| ----- | ----- | ----- | 
| 1 | Running Total | `SUM() OVER()` | 
| 2 | Running Average | `AVG() OVER()` | 
| 3 | Running Count | `COUNT() OVER()` | 
| 4 | Previous Row Value | `LAG()` | 
| 5 | Next Row Value | `LEAD()` | 
| 6 | Previous N Rows | `LAG()` | 
| 7 | Next N Rows | `LEAD()` | 
| 8 | Latest Record per Group | `ROW_NUMBER()` | 
| 9 | First Record per Group | `ROW_NUMBER()` | 
| 10 | Last Record per Group | `ROW_NUMBER()` | 
| 11 | Top N Records per Group | `ROW_NUMBER()` | 
| 12 | Top N per Group (with ties) | `RANK()` | 
| 13 | Top N per Group (no gaps) | `DENSE_RANK()` | 
| 14 | Rank Employees by Salary | `RANK()` | 
| 15 | Dense Ranking Employees | `DENSE_RANK()` | 
| 16 | Nth Highest Salary | `DENSE_RANK()` | 
| 17 | Nth Lowest Salary | `DENSE_RANK()` | 
| 18 | Percent Rank of Row | `PERCENT_RANK()` | 
| 19 | Cumulative Distribution | `CUME_DIST()` | 
| 20 | Bucket Data into N Parts | `NTILE()` | 
| 21 | Moving Average (N days) | `AVG() OVER()` | 
| 22 | Moving Sum (N days) | `SUM() OVER()` | 
| 23 | Moving Count (N days) | `COUNT() OVER()` | 
| 24 | Moving Min (N days) | `MIN() OVER()` | 
| 25 | Moving Max (N days) | `MAX() OVER()` | 
| 26 | First Value in Window | `FIRST_VALUE()` | 
| 27 | Last Value in Window | `LAST_VALUE()` | 
| 28 | Nth Value in Window | `NTH_VALUE()` | 
| 29 | Ignore Nulls (First Value) | `FIRST_VALUE() IGNORE NULLS` | 
| 30 | Ignore Nulls (Last Value) | `LAST_VALUE() IGNORE NULLS` | 
| 31 | Cumulative Sum | `SUM() OVER()` | 
| 32 | Cumulative Count | `COUNT() OVER()` | 
| 33 | Cumulative Min | `MIN() OVER()` | 
| 34 | Cumulative Max | `MAX() OVER()` | 
| 35 | Year over Year Comparison | `LAG()` | 
| 36 | Month over Month Comparison | `LAG()` | 
| 37 | Day over Day Comparison | `LAG()` | 
| 38 | Compare with Next Row | `LEAD()` | 
| 39 | Detect Change in Value | `LAG()` | 
| 40 | Consecutive Date Analysis | `LAG()` | 
| 41 | Find Gaps in Sequence | `LAG()` | 
| 42 | Sessionization | `LAG()` | 
| 43 | Deduplicate (Keep Latest) | `ROW_NUMBER()` | 
| 44 | Deduplicate (Keep First) | `ROW_NUMBER()` | 
| 45 | Remove Duplicates | `ROW_NUMBER()` | 
| 46 | Compute Row Difference | `LAG()` | 
| 47 | Compute Row Difference (Next) | `LEAD()` | 
| 48 | Rank Within Partition | `RANK()` | 
| 49 | Dense Rank Within Partition | `DENSE_RANK()` | 
| 50 | Row Number Within Partition | `ROW_NUMBER()` | 

## 2. Family Groupings

To learn efficiently, we will consolidate the 50 patterns into 5 core families. Repeating concepts will be taught as a single primary lesson with context-specific variations.

1. **Aggregates over window (Running / Cumulative / Moving)** (Patterns: 1, 2, 3, 21-25, 31-34)

2. **Navigation & Value Retrieval** (Patterns: 4-7, 26-30, 38)

3. **Ranking & Pagination** (Patterns: 8-17, 48-50)

4. **Distribution & Bucketing** (Patterns: 18-20)

5. **Applied Analytical Patterns (Dedupe, Gaps, Time-Series)** (Patterns: 35-37, 39-47)

## 3. Shared Schema & Seed Data

Run this in your PostgreSQL 15+ environment. It is carefully crafted with edge cases: `NULL` values, tied salaries, duplicate logs, and date gaps to test every window function properly.

```
-- 1. Employees (Tests: Ties, NULLs, Ranking)
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    dept_id INT,
    salary DECIMAL(10,2)
);

INSERT INTO employees VALUES
(1, 'Alice', 10, 90000.00),
(2, 'Bob', 10, 90000.00),     -- Tie with Alice
(3, 'Charlie', 10, 85000.00),
(4, 'Diana', 20, 120000.00),
(5, 'Evan', 20, 120000.00),    -- Tie with Diana
(6, 'Fiona', 20, 95000.00),
(7, 'George', NULL, 60000.00), -- NULL department
(8, 'Hannah', 30, NULL);       -- NULL salary

-- 2. Daily Sales (Tests: Running totals, Missing days)
CREATE TABLE daily_sales (
    sale_date DATE PRIMARY KEY,
    revenue DECIMAL(10,2)
);

INSERT INTO daily_sales VALUES
('2023-10-01', 150.00),
('2023-10-02', 200.00),
('2023-10-03', 100.00),
-- Gap: 2023-10-04 is missing
('2023-10-05', 300.00),
('2023-10-06', 250.00);

-- 3. User Login Events (Tests: Duplicates, Sessionization, Gaps)
CREATE TABLE user_events (
    event_id INT,
    user_id INT,
    event_time TIMESTAMP,
    event_type VARCHAR(20)
);

INSERT INTO user_events VALUES
(1, 101, '2023-11-01 08:00:00', 'login'),
(2, 101, '2023-11-01 08:05:00', 'click'),
(3, 101, '2023-11-01 08:05:00', 'click'), -- Exact duplicate time
(4, 101, '2023-11-01 14:00:00', 'login'), -- New session (gap > 5 hrs)
(5, 102, '2023-11-01 09:00:00', 'login'),
(6, 102, '2023-11-01 09:01:00', 'logout');

```

## 4. Window Function Anatomy

Before diving into the patterns, memorize the core anatomy of a window function.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       WINDOW FUNCTION SYNTAX                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FUNCTION_NAME ( expression ) OVER (                                    │
│    │                                                                    │
│    ├─▶ PARTITION BY column_name      ◀ Groups data (like GROUP BY)      │
│    │                                   but keeps all rows intact.       │
│    │                                                                    │
│    ├─▶ ORDER BY column_name DESC     ◀ Sorts rows WITHIN each group.    │
│    │                                                                    │
│    └─▶ ROWS BETWEEN 1 PRECEDING      ◀ The "Frame Clause". Defines      │
│                 AND CURRENT ROW        the sliding window of rows       │
│                                        relative to the current row.     │
│  )                                                                      │
└─────────────────────────────────────────────────────────────────────────┘

```

## Family 1: Aggregates over window (Running, Cumulative, Moving)

### #1, #3, #31, #32 Running Total & Count -> `SUM()`, `COUNT()`

**1. One-line idea:** Calculate a continuously updating sum or count row by row, from the start of the dataset (or partition) to the current row.
**2. Memory hook:** The "Snowball" — it gathers more mass as it rolls down the rows.
**3. Syntax:** `SUM(revenue) OVER (ORDER BY sale_date)`
**4. Diagram:**

```
INPUT (daily_sales)   FRAME (Unbounded Preceding to Current Row)   OUTPUT (run_total)
┌───────┬──────┐      ┌──────────────────────────────────────┐     ┌────────┐
│ Date  │ Rev  │      │ 10-01: 150                           │────▶│ 150    │
├───────┼──────┤      ├──────────────────────────────────────┤     ├────────┤
│ 10-02 │ 200  │◀─────│ 10-01: 150                           │     │        │
├───────┼──────┤      │ 10-02: 200                           │────▶│ 350    │ ◀ CURRENT ROW
│ 10-03 │ 100  │      ├──────────────────────────────────────┤     ├────────┤
├───────┼──────┤      │ 10-01: 150                           │     │        │
│ 10-05 │ 300  │      │ 10-02: 200                           │     │        │
└───────┴──────┘      │ 10-03: 100                           │────▶│ 450    │
                      └──────────────────────────────────────┘     └────────┘

```

**5. Query:**

```
SELECT 
    sale_date, 
    revenue,
    SUM(revenue) OVER (ORDER BY sale_date) AS running_total,
    COUNT(revenue) OVER (ORDER BY sale_date) AS running_count
FROM daily_sales;

```

**6. Output:**

| sale_date | revenue | running_total | running_count | 
| ----- | ----- | ----- | ----- | 
| 2023-10-01 | 150.00 | 150.00 | 1 | 
| 2023-10-02 | 200.00 | 350.00 | 2 | 
| 2023-10-03 | 100.00 | 450.00 | 3 | 
| 2023-10-05 | 300.00 | 750.00 | 4 | 
| 2023-10-06 | 250.00 | 1000.00 | 5 | 

**7. How it works:**

1. **Partition:** None specified, so the entire table is one group.

2. **Order:** Rows are sorted chronologically by `sale_date`.

3. **Frame:** Because there is an `ORDER BY`, the default frame applies: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.

4. **Compute:** It sums/counts all rows from the top of the ordered list down to the current row.

**8. Variations:**

* Add `PARTITION BY dept_id` before the `ORDER BY` to maintain a separate running total for each department.

**9. Pitfalls:**

* **Missing `ORDER BY`**: If you write `SUM(revenue) OVER()`, you get the **grand total** on every row, not a running total.

* **Ties**: The default frame is `RANGE`. If two rows have the exact same `sale_date`, they will be processed together, and both will show the same combined total instead of incrementing one by one. (Oracle note: Same behavior).

**10. Practice:**

* **Easy:** Get a running count of login events per user in `user_events`.

* **Medium:** Calculate a running total of employee salaries, partitioned by `dept_id`.

* **Hard:** Calculate a running sum of salaries, but ensure tied salaries in the same department increment one by one (hint: adjust the `ORDER BY`).

```
-- Easy
SELECT user_id, event_time, 
       COUNT(*) OVER (PARTITION BY user_id ORDER BY event_time) 
FROM user_events;

-- Medium
SELECT dept_id, emp_name, salary, 
       SUM(salary) OVER (PARTITION BY dept_id ORDER BY salary) 
FROM employees;

-- Hard (Add a unique column to ORDER BY to break ties and enforce ROWS logic over RANGE)
SELECT dept_id, emp_name, salary, 
       SUM(salary) OVER (PARTITION BY dept_id ORDER BY salary, emp_id) 
FROM employees;

```

**11. Interview one-liner:** "To get a running tally, I use an aggregate window function like SUM or COUNT with an ORDER BY clause to enforce a cumulative frame."
**12. Self-check:**

* *Q: What happens if you omit the `ORDER BY` in a `SUM() OVER()`?* A: It returns the grand total for the whole partition on every row.

* *Q: Does `COUNT(salary)` behave differently than `COUNT(*)` in a running count?* A: Yes, `COUNT(salary)` will ignore rows where salary is `NULL`, while `COUNT(*)` counts the row regardless.

### #2, #33, #34 Running Average, Min, & Max -> `AVG()`, `MIN()`, `MAX()`

**1. One-line idea:** Track the highest, lowest, or average value seen *so far* up to the current row.
**2. Memory hook:** The "High-Water Mark" (for Max) or "Personal Best".
**3. Syntax:** `MAX(revenue) OVER (ORDER BY sale_date)`
**4. Diagram:**

```
INPUT (daily_sales)   FRAME (evaluating MAX so far)                OUTPUT (max_so_far)
┌───────┬──────┐      ┌──────────────────────────────────────┐     ┌────────┐
│ Date  │ Rev  │      │ 10-01: [150]                         │────▶│ 150    │
├───────┼──────┤      ├──────────────────────────────────────┤     ├────────┤
│ 10-02 │ 200  │◀─────│ 10-01: 150, 10-02: [200]             │────▶│ 200    │ ◀ CURRENT ROW
├───────┼──────┤      ├──────────────────────────────────────┤     ├────────┤
│ 10-03 │ 100  │      │ 10-01: 150, 10-02: [200], 10-03: 100 │────▶│ 200    │ ◀ (Doesn't beat 200)
└───────┴──────┘      └──────────────────────────────────────┘     └────────┘

```

**5. Query:**

```
SELECT 
    sale_date, 
    revenue,
    MAX(revenue) OVER (ORDER BY sale_date) AS max_revenue_so_far,
    MIN(revenue) OVER (ORDER BY sale_date) AS min_revenue_so_far,
    ROUND(AVG(revenue) OVER (ORDER BY sale_date), 2) AS running_avg
FROM daily_sales;

```

**6. Output:**

| sale_date | revenue | max_revenue_so_far | min_revenue_so_far | running_avg | 
| ----- | ----- | ----- | ----- | ----- | 
| 2023-10-01 | 150.00 | 150.00 | 150.00 | 150.00 | 
| 2023-10-02 | 200.00 | 200.00 | 150.00 | 175.00 | 
| 2023-10-03 | 100.00 | 200.00 | 100.00 | 150.00 | 
| 2023-10-05 | 300.00 | 300.00 | 100.00 | 187.50 | 
| 2023-10-06 | 250.00 | 300.00 | 100.00 | 200.00 | 

**7. How it works:**

1. **Partition:** Entire table (default).

2. **Order:** Chronologically by date.

3. **Frame:** Start of table down to the current row.

4. **Compute:** Looks at all values in the frame and extracts the single absolute Max, Min, or Average.

**8. Variations:**

* Find the lowest salary in each department *so far* by adding `PARTITION BY dept_id`.

**9. Pitfalls:**

* Running averages are heavily skewed by the first few rows and lose sensitivity over time as the denominator (row count) grows large.

* *Oracle note:* Same syntax and behavior.

**10. Practice:**

* **Easy:** Show the running average of salaries in the whole company ordered by `emp_id`.

* **Medium:** For each user in `user_events`, find the latest `event_time` seen so far.

* **Hard:** Why might a running Minimum never change after the first few rows?

```
-- Easy
SELECT emp_name, salary, AVG(salary) OVER(ORDER BY emp_id) FROM employees;

-- Medium
SELECT user_id, event_time, MAX(event_time) OVER(PARTITION BY user_id ORDER BY event_time) FROM user_events;

-- Hard
-- Because a running MIN evaluates all historical rows. Once it hits a very low value (or 0), future rows are unlikely to be lower, causing the "min_so_far" to flatline.

```

**11. Interview one-liner:** "MAX or MIN over a cumulative window allows you to easily track high-water marks and personal bests sequentially."
**12. Self-check:**

* *Q: Can `running_avg` go up and down?* A: Yes, depending on whether the current row is higher or lower than the previous running average.

* *Q: Can `max_so_far` go down?* A: No, a cumulative max can only stay flat or increase.

### #21 - #25 Moving Aggregates (N Days/Rows) -> `AVG() OVER (ROWS...)`

**1. One-line idea:** Compute aggregates over a strict sliding window (e.g., "last 3 days") instead of the entire history to smooth out volatility.
**2. Memory hook:** The "Magnifying Glass" — a fixed-size window sliding over your data.
**3. Syntax:** `AVG(revenue) OVER (ORDER BY sale_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)`
**4. Diagram:**

```
INPUT               FRAME (2 Preceding + Current)            OUTPUT (3-row AVG)
┌───────┬─────┐     ┌──────────────────────────────────┐     ┌──────┐
│ 10-01 │ 150 │◀────│ 10-01 (Current) -> 150 / 1       │────▶│ 150  │
├───────┼─────┤     ├──────────────────────────────────┤     ├──────┤
│ 10-02 │ 200 │◀────│ 10-01, 10-02 (Curr) -> 350 / 2   │────▶│ 175  │
├───────┼─────┤     ├──────────────────────────────────┤     ├──────┤
│ 10-03 │ 100 │◀────│ 10-01, 10-02, 10-03 -> 450 / 3   │────▶│ 150  │ ◀ CURRENT ROW
├───────┼─────┤     ├──────────────────────────────────┤     ├──────┤
│ 10-05 │ 300 │     │ 10-02, 10-03, 10-05 -> 600 / 3   │────▶│ 200  │ ◀ Notice 10-01 fell out!
└───────┴─────┘     └──────────────────────────────────┘     └──────┘

```

**5. Query:**

```
SELECT 
    sale_date, 
    revenue,
    -- 3 physical rows average
    ROUND(AVG(revenue) OVER (
        ORDER BY sale_date 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ), 2) AS moving_avg_3_rows,
    
    -- 3 calendar days average (handles the missing 10-04 gap safely!)
    ROUND(AVG(revenue) OVER (
        ORDER BY sale_date 
        RANGE BETWEEN INTERVAL '2 days' PRECEDING AND CURRENT ROW
    ), 2) AS moving_avg_3_days
FROM daily_sales;

```

**6. Output:**

| sale_date | revenue | moving_avg_3_rows | moving_avg_3_days | 
| ----- | ----- | ----- | ----- | 
| 2023-10-01 | 150.00 | 150.00 | 150.00 | 
| 2023-10-02 | 200.00 | 175.00 | 175.00 | 
| 2023-10-03 | 100.00 | 150.00 | 150.00 | 
| 2023-10-05 | 300.00 | 200.00 *(200+100+300/3)* | 200.00 *(100+300/2)* | 
| 2023-10-06 | 250.00 | 216.67 *(100+300+250/3)* | 275.00 *(300+250/2)* | 

**7. How it works:**

1. **Partition/Order:** Sorted by date.

2. **Frame (ROWS):** Grabs exactly the current row and up to 2 physical rows above it.

3. **Frame (RANGE):** Looks at the `sale_date` of the current row, subtracts 2 days, and averages all rows that fall in that date span.

4. **Compute:** Calculates the aggregate for just that small, sliding subset.

**8. Variations:**

* Centered moving average: `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING`.

**9. Pitfalls:**

* **ROWS vs RANGE with Gaps:** Notice on `10-05`, the `ROWS` calculation grabs `10-02, 10-03, 10-05` (3 physical rows). The `RANGE` calculation grabs `10-03, 10-05` (since 10-02 is 3 days ago, out of the '2 days' interval). **If you have date gaps, always use `RANGE` for true N-day moving averages.**

* **Oracle Note:** Oracle interval syntax is slightly different: `RANGE BETWEEN INTERVAL '2' DAY PRECEDING AND CURRENT ROW` (no 's' on day, quote only the number).

**10. Practice:**

* **Easy:** Calculate a 2-row moving sum of `revenue`.

* **Medium:** Calculate a moving maximum of `salary` for the current row and 1 row preceding in the `employees` table.

* **Hard:** Calculate a 7-day moving average using `RANGE`.

```
-- Easy
SELECT sale_date, SUM(revenue) OVER(ORDER BY sale_date ROWS BETWEEN 1 PRECEDING AND CURRENT ROW) FROM daily_sales;

-- Medium
SELECT emp_name, salary, MAX(salary) OVER(ORDER BY emp_id ROWS BETWEEN 1 PRECEDING AND CURRENT ROW) FROM employees;

-- Hard
SELECT sale_date, AVG(revenue) OVER(ORDER BY sale_date RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW) FROM daily_sales;

```

**11. Interview one-liner:** "To calculate a moving average, I explicitly define the window frame using ROWS for a physical count, or RANGE with an INTERVAL to account for missing dates."
**12. Self-check:**

* *Q: What happens to a moving average on the very first row?* A: It only averages 1 row (itself) because there are no preceding rows.

* *Q: Why is RANGE better than ROWS for time-series data?* A: Time-series data often has missing days (weekends, holidays). `ROWS` pulls older, irrelevant data to fill the quota, while `RANGE` respects the actual calendar window.

## Family 2: Navigation & Value Retrieval

### #4, #5, #6, #7, #38 Previous & Next Rows -> `LAG()`, `LEAD()`

**1. One-line idea:** Fetch a value from a row sequentially before (`LAG`) or after (`LEAD`) the current row without using complex self-joins.
**2. Memory hook:** Time travel — `LAG` looks to the past, `LEAD` looks to the future.
**3. Syntax:** `LAG(column_name, offset, default_value) OVER (ORDER BY column_name)`
**4. Diagram:**

```
INPUT (daily_sales)                       OUTPUT (lag vs lead)
┌───────┬──────┐                          ┌───────┬────────────┬────────────┐
│ Date  │ Rev  │                          │ Date  │ prev_day   │ next_day   │
├───────┼──────┤                          ├───────┼────────────┼────────────┤
│ 10-01 │ 150  │◀─┐                 ┌────▶│ 10-01 │ NULL       │ 200        │
├───────┼──────┤  │(LAG 1)   (LEAD 1)│    ├───────┼────────────┼────────────┤
│ 10-02 │ 200  │◀─┴── CURRENT ROW ───┴───▶│ 10-02 │ 150        │ 100        │
├───────┼──────┤                          ├───────┼────────────┼────────────┤
│ 10-03 │ 100  │                          │ 10-03 │ 200        │ 300        │
└───────┴──────┘                          └───────┴────────────┴────────────┘

```

**5. Query:**

```
SELECT 
    sale_date, 
    revenue,
    LAG(revenue, 1) OVER (ORDER BY sale_date) AS prev_rev,
    LEAD(revenue, 1) OVER (ORDER BY sale_date) AS next_rev,
    LAG(revenue, 2, 0.00) OVER (ORDER BY sale_date) AS prev_2_rev_with_default
FROM daily_sales;

```

**6. Output:**

| sale_date | revenue | prev_rev | next_rev | prev_2_rev_with_default | 
| ----- | ----- | ----- | ----- | ----- | 
| 2023-10-01 | 150.00 | NULL | 200.00 | 0.00 | 
| 2023-10-02 | 200.00 | 150.00 | 100.00 | 0.00 | 
| 2023-10-03 | 100.00 | 200.00 | 300.00 | 150.00 | 
| 2023-10-05 | 300.00 | 100.00 | 250.00 | 200.00 | 
| 2023-10-06 | 250.00 | 300.00 | NULL | 100.00 | 

**7. How it works:**

1. **Partition:** None specified (entire table is one partition).

2. **Order:** Chronologically by `sale_date`.

3. **Frame:** `LAG` and `LEAD` **do not use frame clauses** (`ROWS`/`RANGE`). They operate purely on the sequential `ORDER BY` position.

4. **Compute:** Shifts the target column up or down by the specified offset.

**8. Variations:**

* Add `PARTITION BY` to find the previous login event *per user*.

**9. Pitfalls:**

* Forgetting that `LAG` retrieves a value based on *row position*, not the literal calendar date. In our data, `LAG` for `10-05` pulls the value for `10-03` because `10-04` is missing.

* *Oracle Note:* Identical behavior.

**10. Practice:**

* **Easy:** Find the previous event type for each user in `user_events`.

* **Medium:** Retrieve the next highest salary in the entire company for each employee.

* **Hard:** Calculate the month-over-month (row-over-row) revenue difference in `daily_sales`, returning '0' instead of NULL for the first row.

```
-- Easy
SELECT user_id, event_time, event_type,
       LAG(event_type) OVER (PARTITION BY user_id ORDER BY event_time) 
FROM user_events;

-- Medium
SELECT emp_name, salary,
       LEAD(salary) OVER (ORDER BY salary ASC) 
FROM employees;

-- Hard
SELECT sale_date, revenue,
       revenue - LAG(revenue, 1, revenue) OVER (ORDER BY sale_date) AS rev_diff
FROM daily_sales;

```

**11. Interview one-liner:** "To compare a row against preceding or succeeding rows without expensive self-joins, I use LAG and LEAD."
**12. Self-check:**

* *Q: What is the default offset if you just write `LAG(revenue)`?* A: The default offset is 1.

* *Q: Can I use `ROWS BETWEEN` with `LAG()`?* A: No, `LAG` and `LEAD` do not accept a window frame clause.

### #26, #27, #29, #30 Boundary Values -> `FIRST_VALUE()`, `LAST_VALUE()`

**1. One-line idea:** Extract the very first or very last value within the defined window frame.
**2. Memory hook:** The Bookends.
**3. Syntax:** `LAST_VALUE(salary) OVER (PARTITION BY dept_id ORDER BY salary ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)`
**4. Diagram:**

```
INPUT (dept 10)       FRAME (Unbounded Preceding to Following)   OUTPUT (last_val)
┌───────┬──────┐      ┌──────────────────────────────────────┐     ┌────────┐
│ Name  │ Sal  │      │ Charlie: 85k                         │────▶│ 90k    │
├───────┼──────┤      ├──────────────────────────────────────┤     ├────────┤
│ Char  │ 85k  │      │ Charlie: 85k                         │     │        │
├───────┼──────┤      │ Alice: 90k    ◀ CURRENT ROW          │────▶│ 90k    │
│ Alice │ 90k  │      │ Bob: 90k                             │     │        │
├───────┼──────┤      ├──────────────────────────────────────┤     ├────────┤
│ Bob   │ 90k  │      │ Charlie: 85k                         │────▶│ 90k    │
└───────┴──────┘      │ Alice: 90k                           │     └────────┘
                      │ Bob: 90k                             │
                      └──────────────────────────────────────┘

```

**5. Query:**

```
SELECT 
    dept_id, 
    emp_name, 
    salary,
    FIRST_VALUE(salary) OVER (
        PARTITION BY dept_id 
        ORDER BY salary
    ) AS lowest_dept_salary,
    
    LAST_VALUE(salary) OVER (
        PARTITION BY dept_id 
        ORDER BY salary 
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS highest_dept_salary
FROM employees
WHERE dept_id IS NOT NULL;

```

**6. Output:**

| dept_id | emp_name | salary | lowest_dept_salary | highest_dept_salary | 
| ----- | ----- | ----- | ----- | ----- | 
| 10 | Charlie | 85000.00 | 85000.00 | 90000.00 | 
| 10 | Alice | 90000.00 | 85000.00 | 90000.00 | 
| 10 | Bob | 90000.00 | 85000.00 | 90000.00 | 
| 20 | Fiona | 95000.00 | 95000.00 | 120000.00 | 
| 20 | Diana | 120000.00 | 95000.00 | 120000.00 | 
| 20 | Evan | 120000.00 | 95000.00 | 120000.00 | 
| 30 | Hannah | NULL | NULL | NULL | 

**7. How it works:**

1. **Partition:** Restarts the calculation for every `dept_id`.

2. **Order:** Sorts employees from lowest to highest salary.

3. **Frame:** `FIRST_VALUE` uses the default frame (start of group to current row). `LAST_VALUE` explicitly uses `UNBOUNDED FOLLOWING` to look ahead to the true end of the group.

4. **Compute:** Grabs the specified column's value from the top or bottom row of the frame.

**8. Variations:**

* Ignore missing data: `FIRST_VALUE(salary) IGNORE NULLS OVER (...)` (Standardized in PG 15+ and Oracle).

**9. Pitfalls:**

* **The LAST_VALUE Trap:** By default, a window frame ends at the `CURRENT ROW`. If you omit the explicit frame clause, `LAST_VALUE()` will just return the current row's value, because the "last" row in the frame *is* the current row! Always specify `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` for `LAST_VALUE`.

* *Oracle Note:* Oracle inherently supports `IGNORE NULLS`. If working in older PostgreSQL versions (<15) that lack `IGNORE NULLS` for these functions, the workaround is to filter out nulls in a subquery or CTE beforehand.

**10. Practice:**

* **Easy:** Find the first login time for each user in `user_events`.

* **Medium:** Find the last event type for each user in `user_events` (don't forget the frame!).

* **Hard:** Re-write the `LAST_VALUE` highest salary query using `FIRST_VALUE` instead, to avoid the frame trap.

```
-- Easy
SELECT user_id, event_time, 
       FIRST_VALUE(event_time) OVER (PARTITION BY user_id ORDER BY event_time) 
FROM user_events;

-- Medium
SELECT user_id, event_type, 
       LAST_VALUE(event_type) OVER (
           PARTITION BY user_id 
           ORDER BY event_time 
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) 
FROM user_events;

-- Hard
SELECT dept_id, emp_name, salary,
       FIRST_VALUE(salary) OVER (
           PARTITION BY dept_id 
           ORDER BY salary DESC -- Flip the sort!
       ) 
FROM employees;

```

**11. Interview one-liner:** "FIRST_VALUE and LAST_VALUE fetch the bookends of a window frame, but you must manually expand the frame to UNBOUNDED FOLLOWING to use LAST_VALUE correctly."
**12. Self-check:**

* *Q: Why did `lowest_dept_salary` not need an explicit frame clause?* A: Because the default frame always starts at `UNBOUNDED PRECEDING`, so the first row is always in the frame.

* *Q: How does `IGNORE NULLS` change the behavior?* A: It skips any rows containing NULL in the target column when searching for the first or last value.

### #28 Nth Value in Window -> `NTH_VALUE()`

**1. One-line idea:** Extract a value from a specific row position (2nd, 3rd, etc.) within the window frame.
**2. Memory hook:** The Sniper — picks an exact target row regardless of where the current row is.
**3. Syntax:** `NTH_VALUE(salary, 2) OVER (PARTITION BY dept_id ORDER BY salary DESC)`
**4. Diagram:**

```
INPUT (dept 20)       FRAME                                      OUTPUT (2nd_highest)
┌───────┬──────┐      ┌──────────────────────────────────────┐     ┌────────┐
│ Name  │ Sal  │      │ Diana: 120k                          │     │        │
├───────┼──────┤      │ Evan:  120k   ◀ NTH_VALUE(2) TARGET  │────▶│ 120k   │
│ Diana │ 120k │      │ Fiona: 95k                           │     │        │
├───────┼──────┤      └──────────────────────────────────────┘     ├────────┤
│ Evan  │ 120k │      ◀ CURRENT ROW                                │ 120k   │
├───────┼──────┤                                                   ├────────┤
│ Fiona │ 95k  │                                                   │ 120k   │
└───────┴──────┘                                                   └────────┘

```

**5. Query:**

```
SELECT 
    dept_id, 
    emp_name, 
    salary,
    -- Get the 2nd highest salary overall per department
    NTH_VALUE(salary, 2) OVER (
        PARTITION BY dept_id 
        ORDER BY salary DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS second_highest_salary
FROM employees
WHERE dept_id IS NOT NULL;

```

**6. Output:**

| dept_id | emp_name | salary | second_highest_salary | 
| ----- | ----- | ----- | ----- | 
| 10 | Alice | 90000.00 | 90000.00 | 
| 10 | Bob | 90000.00 | 90000.00 | 
| 10 | Charlie | 85000.00 | 90000.00 | 
| 20 | Diana | 120000.00 | 120000.00 | 
| 20 | Evan | 120000.00 | 120000.00 | 
| 20 | Fiona | 95000.00 | 120000.00 | 
| 30 | Hannah | NULL | NULL | 

*(Note: Because of ties, the 1st and 2nd highest salaries might be identical. Ranking functions, which we cover next, are better for true "2nd distinct" logic).*

**7. How it works:**

1. **Partition:** Restarts for each `dept_id`.

2. **Order:** Sorts descending by salary.

3. **Frame:** Expanded to the entire group so rows at the top don't miss targets below them.

4. **Compute:** Looks strictly at row #N within the frame and pulls the target column.

**8. Variations:**

* *Oracle Note:* Oracle allows `NTH_VALUE(col, N) FROM LAST`. PostgreSQL does not support `FROM LAST`.

* *PostgreSQL Workaround:* To emulate `FROM LAST`, flip your `ORDER BY` direction from `ASC` to `DESC` (or vice versa).

**9. Pitfalls:**

* Just like `LAST_VALUE`, if your target `N` is physically below the current row, you will get `NULL` unless you expand the default frame with `UNBOUNDED FOLLOWING`.

* It blindly counts rows. If row 1 and row 2 are ties, `NTH_VALUE(col, 2)` just returns the tie.

**10. Practice:**

* **Easy:** Get the 2nd login event time for user 101.

* **Medium:** Get the 3rd highest salary in the whole company.

* **Hard:** If a department only has 1 employee, what does `NTH_VALUE(salary, 2)` return?

```
-- Easy
SELECT user_id, event_time, 
       NTH_VALUE(event_time, 2) OVER(PARTITION BY user_id ORDER BY event_time ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) 
FROM user_events WHERE user_id = 101;

-- Medium
SELECT emp_name, salary, 
       NTH_VALUE(salary, 3) OVER(ORDER BY salary DESC ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) 
FROM employees;

-- Hard
-- It returns NULL, because the 2nd row does not exist in that partition's frame.

```

**11. Interview one-liner:** "NTH_VALUE extracts an exact positional row from a frame, but like LAST_VALUE, it usually requires expanding the frame to UNBOUNDED FOLLOWING to avoid missing rows below the current one."
**12. Self-check:**

* *Q: Can N be 0 or negative?* A: No, N must be an integer greater than 0.

* *Q: Why use `NTH_VALUE` instead of `LAG`?* A: `LAG` is relative to the current row (e.g., "1 row before me"). `NTH_VALUE` is absolute to the window (e.g., "The 2nd row in the entire group, no matter where I am").

## Family 3: Ranking & Pagination

### #8, #9, #10, #11, #50 Unique Row ID & Top N -> `ROW_NUMBER()`

**1. One-line idea:** Assigns a strictly unique, sequential integer to every row in the partition, ignoring ties completely.
**2. Memory hook:** The Deli Counter Ticket — everyone gets a unique number in line, even if they arrive at the exact same time.
**3. Syntax:** `ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC)`
**4. Diagram:**

```
INPUT (dept 10)       FRAME (Whole Partition)                  OUTPUT (rn)
┌───────┬──────┐      ┌──────────────────────────────────────┐     ┌───┐
│ Name  │ Sal  │      │ Alice: 90k (Tie)                     │────▶│ 1 │
├───────┼──────┤      ├──────────────────────────────────────┤     ├───┤
│ Alice │ 90k  │      │ Bob: 90k (Tie)   ◀ CURRENT ROW       │────▶│ 2 │
├───────┼──────┤      ├──────────────────────────────────────┤     ├───┤
│ Bob   │ 90k  │      │ Charlie: 85k                         │────▶│ 3 │
├───────┼──────┤      └──────────────────────────────────────┘     └───┘
│ Char  │ 85k  │      
└───────┴──────┘      

```

**5. Query:**

```
SELECT 
    dept_id, 
    emp_name, 
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY dept_id 
        ORDER BY salary DESC
    ) AS rn
FROM employees
WHERE dept_id = 10;

```

**6. Output:**

| dept_id | emp_name | salary | rn | 
| ----- | ----- | ----- | ----- | 
| 10 | Alice | 90000.00 | 1 | 
| 10 | Bob | 90000.00 | 2 | 
| 10 | Charlie | 85000.00 | 3 | 

**7. How it works:**

1. **Partition:** Divides the data by `dept_id`.

2. **Order:** Sorts by `salary DESC`.

3. **Frame:** Ranking functions evaluate the whole partition; window frames (`ROWS`/`RANGE`) are not allowed.

4. **Compute:** Starts at 1 and increments by exactly 1 for each row, arbitrarily breaking the tie between Alice and Bob.

**8. Variations:**

* **Find the Latest/First Record (Patterns #8, #9, #10):** Wrap the `ROW_NUMBER()` query in a CTE and filter `WHERE rn = 1`. To get the "Last" record, just flip the `ORDER BY` to `ASC`.

* **Top N Records (Pattern #11):** Filter `WHERE rn <= N`.

**9. Pitfalls:**

* **Non-deterministic ties:** Notice Alice got 1 and Bob got 2. On a different day, the database might give Bob 1 and Alice 2. Always add a secondary unique column to the `ORDER BY` (e.g., `ORDER BY salary DESC, emp_id ASC`) to make tie-breaking deterministic.

* *Oracle Note:* Syntax and behavior are identical.

**10. Practice:**

* **Easy:** Assign a row number to every login event per user, ordered chronologically.

* **Medium:** Find the latest login event (`event_time`) for each user using a CTE and `ROW_NUMBER()`.

* **Hard:** Get the top 2 highest paid employees per department, ensuring consistent tie-breaking.

```
-- Easy
SELECT user_id, event_time, event_type,
       ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY event_time ASC) AS event_seq
FROM user_events;

-- Medium
WITH RankedEvents AS (
    SELECT user_id, event_time, event_type,
           ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY event_time DESC) as rn
    FROM user_events
)
SELECT user_id, event_time, event_type FROM RankedEvents WHERE rn = 1;

-- Hard
WITH RankedEmps AS (
    SELECT dept_id, emp_name, salary,
           ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC, emp_id ASC) as rn
    FROM employees
)
SELECT dept_id, emp_name, salary FROM RankedEmps WHERE rn <= 2;

```

**11. Interview one-liner:** "ROW_NUMBER generates a strictly sequential integer for each row, making it the perfect tool for deduplication or fetching exactly N rows per group regardless of ties."
**12. Self-check:**

* *Q: Can `ROW_NUMBER()` output the sequence `1, 1, 2`?* A: No. It never repeats numbers within a partition.

* *Q: Do I need a `FRAME` clause for `ROW_NUMBER()`?* A: No, frames are illegal for ranking functions.

### #12, #14, #48 Ranking With Gaps -> `RANK()`

**1. One-line idea:** Assigns the same rank to tied values, but skips subsequent numbers to account for the ties.
**2. Memory hook:** Olympic Medals — if two athletes tie for Gold (1), the next athlete gets Bronze (3), not Silver (2).
**3. Syntax:** `RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC)`
**4. Diagram:**

```
INPUT (dept 20)       FRAME (Whole Partition)                  OUTPUT (rank)
┌───────┬──────┐      ┌──────────────────────────────────────┐     ┌───┐
│ Name  │ Sal  │      │ Diana: 120k (Tie)                    │────▶│ 1 │
├───────┼──────┤      ├──────────────────────────────────────┤     ├───┤
│ Diana │ 120k │      │ Evan: 120k (Tie) ◀ CURRENT ROW       │────▶│ 1 │
├───────┼──────┤      ├──────────────────────────────────────┤     ├───┤
│ Evan  │ 120k │      │ Fiona: 95k                           │────▶│ 3 │
├───────┼──────┤      └──────────────────────────────────────┘     └───┘
│ Fiona │ 95k  │      
└───────┴──────┘      

```

**5. Query:**

```
SELECT 
    dept_id, 
    emp_name, 
    salary,
    RANK() OVER (
        PARTITION BY dept_id 
        ORDER BY salary DESC
    ) AS rnk
FROM employees
WHERE dept_id = 20;

```

**6. Output:**

| dept_id | emp_name | salary | rnk | 
| ----- | ----- | ----- | ----- | 
| 20 | Diana | 120000.00 | 1 | 
| 20 | Evan | 120000.00 | 1 | 
| 20 | Fiona | 95000.00 | 3 | 

**7. How it works:**

1. **Partition:** Divides the data by `dept_id`.

2. **Order:** Sorts by `salary DESC`.

3. **Compute:** Evaluates the `salary`. Since Diana and Evan have the identical `120000.00`, they both receive rank 1. The function then counts the total rows processed so far (2) and assigns rank `3` to Fiona.

**8. Variations:**

* Use `RANK()` for **Top N per Group (with ties) (Pattern #12)**. If you want the "Top 2" and there's a 3-way tie for 1st place, `RANK() <= 2` will return all 3 people.

**9. Pitfalls:**

* Mathematical gaps. If you need a contiguous sequence of integers for math or UI display, `RANK()` will break your logic whenever ties exist.

* *Oracle Note:* Identical behavior.

**10. Practice:**

* **Easy:** Rank all employees in the company by salary ascending (lowest gets 1).

* **Medium:** Find all employees who hold the #1 rank for salary in their department.

* **Hard:** If 4 people tie for rank 1, what rank does the 5th person get when using `RANK()`?

```
-- Easy
SELECT emp_name, salary, RANK() OVER(ORDER BY salary ASC) FROM employees;

-- Medium
WITH Ranked AS (
    SELECT emp_name, dept_id, salary, RANK() OVER(PARTITION BY dept_id ORDER BY salary DESC) as rnk 
    FROM employees
)
SELECT * FROM Ranked WHERE rnk = 1;

-- Hard
-- The 5th person gets rank 5.

```

**11. Interview one-liner:** "RANK assigns tied values the same number but leaves gaps in the chronological numbering sequence immediately after the ties."
**12. Self-check:**

* *Q: Can `RANK()` output the sequence `1, 2, 2, 3`?* A: No, it would output `1, 2, 2, 4`.

* *Q: How is `RANK()` different from `ROW_NUMBER()` on a column with all unique values?* A: They behave exactly the same if there are no ties.

### #13, #15, #16, #17, #49 Dense Ranking & Nth Highest -> `DENSE_RANK()`

**1. One-line idea:** Assigns the same rank to tied values, but does *not* leave gaps in the subsequent numbering.
**2. Memory hook:** The Dense Pack — no empty spaces left behind.
**3. Syntax:** `DENSE_RANK() OVER (ORDER BY salary DESC)`
**4. Diagram:**

```
INPUT (dept 20)       FRAME (Whole Partition)                  OUTPUT (drank)
┌───────┬──────┐      ┌──────────────────────────────────────┐     ┌───┐
│ Name  │ Sal  │      │ Diana: 120k (Tie)                    │────▶│ 1 │
├───────┼──────┤      ├──────────────────────────────────────┤     ├───┤
│ Diana │ 120k │      │ Evan: 120k (Tie) ◀ CURRENT ROW       │────▶│ 1 │
├───────┼──────┤      ├──────────────────────────────────────┤     ├───┤
│ Evan  │ 120k │      │ Fiona: 95k                           │────▶│ 2 │
├───────┼──────┤      └──────────────────────────────────────┘     └───┘
│ Fiona │ 95k  │      
└───────┴──────┘      

```

**5. Query:**

```
SELECT 
    dept_id, 
    emp_name, 
    salary,
    ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC) as rn,
    RANK() OVER(PARTITION BY dept_id ORDER BY salary DESC) as rnk,
    DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS drank
FROM employees
WHERE dept_id = 20;

```

**6. Output:** *(Side-by-side comparison on ties!)*

| dept_id | emp_name | salary | rn | rnk | drank | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| 20 | Diana | 120000.00 | 1 | 1 | 1 | 
| 20 | Evan | 120000.00 | 2 | 1 | 1 | 
| 20 | Fiona | 95000.00 | 3 | 3 | 2 | 

**7. How it works:**

1. **Compute:** Like `RANK()`, it evaluates the `salary` and gives Diana and Evan rank 1. However, instead of counting the total rows, it just increments the *distinct* rank value by 1. Fiona gets rank 2.

**8. Variations:**

* **Nth Highest Salary (Pattern #16):** This is the classic LeetCode problem. To find the true "2nd Highest Salary" in a company, you *must* use `DENSE_RANK()`. If you use `ROW_NUMBER` or `RANK`, ties at the #1 spot will consume the #2 spot.

* **Nth Lowest Salary (Pattern #17):** Same as above, just change `DESC` to `ASC`.

**9. Pitfalls:**

* The primary pitfall is choosing the wrong ranking function for the business requirement. If business says "Give me the top 3 salaries, and if there are ties, give me the actual 3 highest distinct dollar amounts", you must use `DENSE_RANK()`.

* *Oracle Note:* Identical behavior.

**10. Practice:**

* **Easy:** Assign a dense rank to all employees based on their department (so everyone in dept 10 gets 1, dept 20 gets 2, etc).

* **Medium:** Find the employee(s) with the 2nd highest salary in the entire company.

* **Hard:** Why is `DENSE_RANK()` safer than `NTH_VALUE()` for finding the "2nd highest salary"?

```
-- Easy
SELECT emp_name, dept_id, DENSE_RANK() OVER(ORDER BY dept_id ASC) FROM employees WHERE dept_id IS NOT NULL;

-- Medium
WITH DenseRanked AS (
    SELECT emp_name, salary, DENSE_RANK() OVER(ORDER BY salary DESC) as drank
    FROM employees
)
SELECT * FROM DenseRanked WHERE drank = 2;

-- Hard
-- NTH_VALUE purely looks at the physical row position. If row 1 and row 2 are tied for 1st place, NTH_VALUE(col, 2) returns the 1st place tie. DENSE_RANK groups the distinct values, ensuring 'drank = 2' truly fetches the second distinct mathematical value.

```

**11. Interview one-liner:** "DENSE_RANK ties matching values but prevents numbering gaps, making it strictly necessary when querying for the distinct Nth highest or lowest values."
**12. Self-check:**

* *Q: If 4 people tie for rank 1, what rank does the 5th person get when using `DENSE_RANK()`?* A: Rank 2.

* *Q: When would you use `ROW_NUMBER()` instead of `DENSE_RANK()`?* A: When you strictly want N physical rows returned, such as for UI pagination or data deduplication.

## Family 4: Distribution & Bucketing

### #20 Bucket Data into N Parts -> `NTILE()`

**1. One-line idea:** Divides an ordered dataset into `N` roughly equal-sized buckets, assigning a bucket number (1 to N) to each row.
**2. Memory hook:** The Sorting Hat — it places everyone into houses as evenly as possible.
**3. Syntax:** `NTILE(3) OVER (ORDER BY salary DESC)`
**4. Diagram:**

```
INPUT (6 valid salaries)  FRAME (Whole Partition)                  OUTPUT (NTILE 3)
┌───────┬──────┐          ┌──────────────────────────────────────┐     ┌───┐
│ Name  │ Sal  │          │ Diana: 120k                          │────▶│ 1 │
├───────┼──────┤          ├──────────────────────────────────────┤     ├───┤
│ Diana │ 120k │          │ Evan:  120k                          │────▶│ 1 │
├───────┼──────┤          ├──────────────────────────────────────┤     ├───┤
│ Evan  │ 120k │          │ Fiona: 95k    ◀ CURRENT ROW          │────▶│ 2 │
├───────┼──────┤          ├──────────────────────────────────────┤     ├───┤
│ Fiona │ 95k  │          │ Alice: 90k                           │────▶│ 2 │
├───────┼──────┤          ├──────────────────────────────────────┤     ├───┤
│ Alice │ 90k  │          │ Bob:   90k                           │────▶│ 3 │
├───────┼──────┤          ├──────────────────────────────────────┤     ├───┤
│ Bob   │ 90k  │          │ Char:  85k                           │────▶│ 3 │
├───────┼──────┤          └──────────────────────────────────────┘     └───┘
│ Char  │ 85k  │      
└───────┴──────┘      

```

**5. Query:**

```
SELECT 
    emp_name, 
    salary,
    -- Divide into tertiles (3 groups)
    NTILE(3) OVER (ORDER BY salary DESC, emp_id ASC) AS salary_bucket
FROM employees
WHERE salary IS NOT NULL;

```

**6. Output:**

| emp_name | salary | salary_bucket | 
| ----- | ----- | ----- | 
| Diana | 120000.00 | 1 | 
| Evan | 120000.00 | 1 | 
| Fiona | 95000.00 | 2 | 
| Alice | 90000.00 | 2 | 
| Bob | 90000.00 | 3 | 
| Charlie | 85000.00 | 3 | 

**7. How it works:**

1. **Partition:** None specified (evaluates all valid rows).

2. **Order:** Sorts descending by salary. (Secondary sort by `emp_id` ensures deterministic bucket splits).

3. **Compute:** Takes the total row count (6) and divides by the requested buckets (3) to assign exactly 2 rows per bucket.

**8. Variations:**

* `NTILE(4)` for Quartiles. `NTILE(10)` for Deciles. `NTILE(100)` for Percentiles.

**9. Pitfalls:**

* **Uneven Math & Ties:** If the row count is not perfectly divisible by N, `NTILE` adds the remainder 1 by 1 to the first buckets. For 7 rows into 3 buckets, it outputs sizes 3, 2, 2. It will ruthlessly split ties (notice Alice and Bob both make 90k, but are in different buckets) just to keep bucket sizes mathematically even.

* *Oracle Note:* Identical behavior.

**10. Practice:**

* **Easy:** Divide the `daily_sales` rows into 2 halves (buckets) based on `sale_date`.

* **Medium:** Find the top 33% (Bucket 1 of 3) of users based on their earliest login time.

* **Hard:** If you have 10 rows and use `NTILE(4)`, how many rows will be in Bucket 1 vs Bucket 4?

```
-- Easy
SELECT sale_date, revenue, NTILE(2) OVER (ORDER BY sale_date ASC) as date_half
FROM daily_sales;

-- Medium
WITH LoginBuckets AS (
    SELECT user_id, MIN(event_time) as first_login,
           NTILE(3) OVER(ORDER BY MIN(event_time) ASC) as login_cohort
    FROM user_events
    GROUP BY user_id
)
SELECT user_id FROM LoginBuckets WHERE login_cohort = 1;

-- Hard
-- 10 / 4 = 2 with a remainder of 2. The remainder is distributed to the top buckets. 
-- Bucket 1 gets 3 rows, Bucket 2 gets 3 rows, Bucket 3 gets 2 rows, Bucket 4 gets 2 rows.

```

**11. Interview one-liner:** "NTILE forces data into a fixed number of buckets for things like quartiles, but you must be careful because it will blindly split identical tied values into different buckets to satisfy the math."
**12. Self-check:**

* *Q: Can a row in bucket 2 have the exact same value as a row in bucket 1?* A: Yes, `NTILE` ignores values when distributing remainder rows.

* *Q: How would I find the median using NTILE?* A: You shouldn't. Use the specific `PERCENTILE_CONT` statistical function instead for true medians.

### #18, #19 Percent Rank & Cumulative Distribution -> `PERCENT_RANK()`, `CUME_DIST()`

**1. One-line idea:** Calculates a row's relative position (`PERCENT_RANK`) or the fraction of rows less than or equal to the current row (`CUME_DIST`) strictly between 0.0 and 1.0.
**2. Memory hook:**

* `PERCENT_RANK`: "I scored higher than X% of the class" (First place is 0).

* `CUME_DIST`: "What fraction of the total pie is grouped up to this point?"
  **3. Syntax:** `PERCENT_RANK() OVER (ORDER BY salary ASC)`
  **4. Diagram:**

```
INPUT (6 valid salaries)  FRAME (Math: Rank & Count)               OUTPUT (PR & CD)
┌───────┬──────┐          ┌──────────────────────────────────────┐     ┌────────┬────────┐
│ Name  │ Sal  │          │ Char:  85k (Rank 1)                  │────▶│ PR: 0  │ CD: .16│
├───────┼──────┤          ├──────────────────────────────────────┤     ├────────┼────────┤
│ Char  │ 85k  │          │ Alice: 90k (Rank 2, Tie)             │────▶│ PR: .2 │ CD: .5 │
├───────┼──────┤          ├──────────────────────────────────────┤     ├────────┼────────┤
│ Alice │ 90k  │          │ Bob:   90k (Rank 2, Tie)             │────▶│ PR: .2 │ CD: .5 │
├───────┼──────┤          ├──────────────────────────────────────┤     ├────────┼────────┤
│ Bob   │ 90k  │          │ Fiona: 95k (Rank 4)   ◀ CURRENT ROW  │────▶│ PR: .6 │ CD: .66│
├───────┼──────┤          ├──────────────────────────────────────┤     ├────────┼────────┤
│ Fiona │ 95k  │          │ Diana: 120k (Rank 5, Tie)            │────▶│ PR: .8 │ CD: 1.0│
├───────┼──────┤          ├──────────────────────────────────────┤     ├────────┼────────┤
│ Diana │ 120k │          │ Evan:  120k (Rank 5, Tie)            │────▶│ PR: .8 │ CD: 1.0│
└───────┴──────┘          └──────────────────────────────────────┘     └────────┴────────┘

```

**5. Query:**

```
SELECT 
    emp_name, 
    salary,
    -- Formula: (Rank - 1) / (Total Rows - 1)
    PERCENT_RANK() OVER (ORDER BY salary ASC) AS pr_score,
    
    -- Formula: (Rows preceding & tied) / Total Rows
    CUME_DIST() OVER (ORDER BY salary ASC) AS cd_score
FROM employees
WHERE salary IS NOT NULL;

```

**6. Output:**

| emp_name | salary | pr_score | cd_score | 
| ----- | ----- | ----- | ----- | 
| Charlie | 85000.00 | 0 | 0.16666666666666666 | 
| Alice | 90000.00 | 0.2 | 0.5 | 
| Bob | 90000.00 | 0.2 | 0.5 | 
| Fiona | 95000.00 | 0.6 | 0.6666666666666666 | 
| Diana | 120000.00 | 0.8 | 1 | 
| Evan | 120000.00 | 0.8 | 1 | 

**7. How it works:**

1. **Total Rows:** The engine counts the valid rows (6).

2. **`PERCENT_RANK`:** Fiona gets rank 4. `(4 - 1) / (6 - 1) = 3 / 5 = 0.6`.

3. **`CUME_DIST`:** For Alice & Bob (90k), there are 3 total rows less than or equal to 90k (Charlie, Alice, Bob). `3 / 6 = 0.5`.

**8. Variations:**

* Multiply the output by `100` and round to get clean UI-friendly percentages.

**9. Pitfalls:**

* `PERCENT_RANK` will **always** return `0` for the first row in the window.

* `CUME_DIST` evaluates all tied rows together. If the last 3 rows are tied for the highest value, they all receive a score of `1.0`.

* *Oracle Note:* Identical behavior.

**10. Practice:**

* **Easy:** Find the `PERCENT_RANK` of daily revenue in `daily_sales` to see which day was the best.

* **Medium:** Identify the top 25% of earners in the company using `CUME_DIST`.

* **Hard:** If a partition has only 1 row, what does `PERCENT_RANK()` evaluate to, and why?

```
-- Easy
SELECT sale_date, revenue, PERCENT_RANK() OVER (ORDER BY revenue ASC) as rev_rank 
FROM daily_sales;

-- Medium
WITH Dist AS (
    SELECT emp_name, salary, CUME_DIST() OVER (ORDER BY salary DESC) as cd
    FROM employees WHERE salary IS NOT NULL
)
SELECT * FROM Dist WHERE cd <= 0.25;

-- Hard
-- It evaluates to 0. The formula is (Rank - 1) / (Total Rows - 1). 
-- (1 - 1) / (1 - 1) = 0 / 0. SQL standards dictate this edge case resolves to 0.

```

**11. Interview one-liner:** "PERCENT_RANK evaluates relative standing from 0 to 1, while CUME_DIST measures the exact fraction of the dataset that sits at or below the current row's value."
**12. Self-check:**

* *Q: Which function evaluates the first row as > 0?* A: `CUME_DIST`.

* *Q: Why do Alice and Bob both get 0.5 for `cd_score`?* A: Because `CUME_DIST` includes all tied values in its "less than or equal to" count. Half the company makes 90k or less.

## Family 5: Applied Analytical Patterns

### #43, #44, #45 Deduplicate (Keep First, Latest, or Remove All) -> `ROW_NUMBER()`

**1. One-line idea:** Use a unique row number to identify duplicate records based on specific columns, and filter out any row where the number is greater than 1.
**2. Memory hook:** The Bouncer — checks IDs and only lets the first (or latest) arrival through the door.
**3. Syntax:** `ROW_NUMBER() OVER (PARTITION BY dup_columns ORDER BY sort_column)`
**4. Diagram:**

```
INPUT (user_events dupes)   FRAME (Partition by time/type)         OUTPUT (deduped)
┌────┬────────┬───────┐     ┌──────────────────────────────────┐     ┌────┬────────┐
│ id │ time   │ type  │     │ id 2: 08:05 click (rn=1)         │────▶│ 2  │ click  │
├────┼────────┼───────┤     ├──────────────────────────────────┤     ├────┼────────┤
│ 2  │ 08:05  │ click │     │ id 3: 08:05 click (rn=2) ◀ DUP!  │────▶│    │ FILTER │
├────┼────────┼───────┤     └──────────────────────────────────┘     └────┴────────┘
│ 3  │ 08:05  │ click │     
└────┴────────┴───────┘     

```

**5. Query:**

```
WITH DedupedEvents AS (
    SELECT 
        event_id, 
        user_id, 
        event_time, 
        event_type,
        ROW_NUMBER() OVER (
            -- The columns that define a "duplicate"
            PARTITION BY user_id, event_time, event_type 
            -- How to choose which one to keep (e.g., lowest event_id)
            ORDER BY event_id ASC
        ) AS rn
    FROM user_events
)
SELECT event_id, user_id, event_time, event_type
FROM DedupedEvents
WHERE rn = 1; -- Keep First (Change ORDER BY to DESC to Keep Latest)

```

**6. Output:**

| event_id | user_id | event_time | event_type | 
| ----- | ----- | ----- | ----- | 
| 1 | 101 | 2023-11-01 08:00:00 | login | 
| 2 | 101 | 2023-11-01 08:05:00 | click | 
| 4 | 101 | 2023-11-01 14:00:00 | login | 
| 5 | 102 | 2023-11-01 09:00:00 | login | 
| 6 | 102 | 2023-11-01 09:01:00 | logout | 

**7. How it works:**

1. **Partition:** Group the exact combinations of data you consider to be "the same".

2. **Order:** Sort the group to push the preferred row (earliest, latest, most complete) to the top (rank 1).

3. **Compute:** Assign numbers.

4. **Filter:** The outer query strictly selects `rn = 1`.

**8. Variations:**

* To **Remove Duplicates Completely (Pattern #45)** rather than keeping one, filter using a windowed `COUNT` instead: `WHERE COUNT(*) OVER (PARTITION BY user_id, event_time) = 1`.

**9. Pitfalls:**

* Do not put the `ROW_NUMBER` filter directly in the `WHERE` clause of the same `SELECT` statement. Window functions execute *after* the `WHERE` clause, so you must always use a CTE or Subquery.

**10. Practice:**

* **Easy:** Write a CTE to keep only the highest-paid employee per department in `employees`.

* **Medium:** Deduplicate `daily_sales` if two records existed for the same date (just write the CTE assuming they do).

* **Hard:** Find all exact duplicate salaries in a department and remove *both* people from the results (Pattern #45).

```
-- Easy
WITH Ranked AS (
    SELECT emp_name, dept_id, salary, ROW_NUMBER() OVER(PARTITION BY dept_id ORDER BY salary DESC) as rn FROM employees
)
SELECT * FROM Ranked WHERE rn = 1;

-- Medium
WITH DedupedSales AS (
    SELECT sale_date, revenue, ROW_NUMBER() OVER(PARTITION BY sale_date ORDER BY revenue DESC) as rn FROM daily_sales
)
SELECT * FROM DedupedSales WHERE rn = 1;

-- Hard
WITH Counts AS (
    SELECT emp_name, dept_id, salary, COUNT(*) OVER(PARTITION BY dept_id, salary) as dup_cnt FROM employees
)
SELECT * FROM Counts WHERE dup_cnt = 1;

```

**11. Interview one-liner:** "To deduplicate data, I use ROW_NUMBER partitioned by the duplicate key, sorted by my preferred tie-breaker, and filter for rn=1 in a CTE."
**12. Self-check:**

* *Q: Why can't I just use `GROUP BY`?* A: `GROUP BY` requires you to aggregate (SUM/MAX) all other columns. `ROW_NUMBER` lets you keep the raw, unaggregated row intact.

### #35, #36, #37, #46, #47 Time-Over-Time & Row Differences -> `LAG()`, `LEAD()`

**1. One-line idea:** Compare a row's metric to the immediately preceding/following period to calculate absolute differences or growth percentages (YoY, MoM, DoD).
**2. Memory hook:** The Delta Tracker.
**3. Syntax:** `revenue - LAG(revenue, 1) OVER (ORDER BY sale_date)`
**4. Diagram:**

```
INPUT (daily_sales)             OUTPUT (DoD Growth)
┌───────┬──────┐                ┌───────┬──────┬──────┬────────┐
│ Date  │ Rev  │                │ Date  │ Rev  │ Prev │ Delta  │
├───────┼──────┤                ├───────┼──────┼──────┼────────┤
│ 10-01 │ 150  │◀─┐       ┌────▶│ 10-01 │ 150  │ NULL │ NULL   │
├───────┼──────┤  │(LAG)  │     ├───────┼──────┼──────┼────────┤
│ 10-02 │ 200  │◀─┴─── ───┴────▶│ 10-02 │ 200  │ 150  │ +50    │
├───────┼──────┤                ├───────┼──────┼──────┼────────┤
│ 10-03 │ 100  │                │ 10-03 │ 100  │ 200  │ -100   │
└───────┴──────┘                └───────┴──────┴──────┴────────┘

```

**5. Query:**

```
WITH PreviousSales AS (
    SELECT 
        sale_date, 
        revenue,
        LAG(revenue) OVER (ORDER BY sale_date) AS prev_rev
    FROM daily_sales
)
SELECT 
    sale_date, 
    revenue, 
    prev_rev,
    -- Compute absolute difference
    (revenue - prev_rev) AS absolute_diff,
    -- Compute percentage growth (handle division by zero if prev_rev could be 0)
    ROUND(((revenue - prev_rev) / prev_rev) * 100, 2) AS dod_growth_pct
FROM PreviousSales;

```

**6. Output:**

| sale_date | revenue | prev_rev | absolute_diff | dod_growth_pct | 
| ----- | ----- | ----- | ----- | ----- | 
| 2023-10-01 | 150.00 | NULL | NULL | NULL | 
| 2023-10-02 | 200.00 | 150.00 | 50.00 | 33.33 | 
| 2023-10-03 | 100.00 | 200.00 | \-100.00 | \-50.00 | 
| 2023-10-05 | 300.00 | 100.00 | 200.00 | 200.00 | 
| 2023-10-06 | 250.00 | 300.00 | \-50.00 | \-16.67 | 

**7. How it works:**

1. Use `LAG` to bring the historical value into the current row context.

2. Perform standard row-level arithmetic (`current - historical`) on those two columns in the outer query.

**8. Variations:**

* **MoM or YoY (Patterns #35, #36):** For larger datasets, aggregate your data to the month or year level *first* (using `GROUP BY`), then wrap it in a CTE and apply the `LAG()` function to the grouped results.

**9. Pitfalls:**

* Notice the gap between `10-03` and `10-05`. `LAG` blindly pulled `10-03`'s revenue (100) to compare against `10-05` (300). If strict "Day-over-Day" is required, a missing day breaks the logic. (See the next section on Gaps to fix this).

**10. Practice:**

* **Easy:** Calculate the absolute difference between an employee's salary and the next highest paid employee's salary.

* **Medium:** Calculate the difference in revenue compared to *two* rows prior.

* **Hard:** Replace NULLs in the growth percentage column with a 0%.

```
-- Easy
SELECT emp_name, salary, LEAD(salary) OVER(ORDER BY salary ASC) - salary as diff_to_next FROM employees;

-- Medium
SELECT sale_date, revenue - LAG(revenue, 2) OVER(ORDER BY sale_date) as diff_2_days FROM daily_sales;

-- Hard
WITH Prev AS (SELECT sale_date, revenue, LAG(revenue) OVER(ORDER BY sale_date) as prev_rev FROM daily_sales)
SELECT sale_date, COALESCE(ROUND(((revenue - prev_rev) / prev_rev) * 100, 2), 0) AS dod_growth FROM Prev;

```

**11. Interview one-liner:** "To calculate Time-over-Time metrics, I align current and past metrics on the same row using LAG, then apply percentage growth math in the outer query."
**12. Self-check:**

* *Q: Why wrap this in a CTE? Can't I just do `revenue - LAG(revenue)`?* A: Yes, you can do it inline as `revenue - LAG(revenue) OVER(...)`. The CTE is just cleaner for reading and reusing the `LAG` value multiple times (like in the percentage denominator).

### #39, #40, #41 Detect Changes, Gaps, & Consecutive Dates -> `LAG()`

**1. One-line idea:** Compare a row's date or state to the previous row's date or state to explicitly flag gaps in sequences or detect when a value has transitioned.
**2. Memory hook:** The Tripwire — triggers an alert when the expected continuous sequence is broken.
**3. Syntax:** `sale_date - LAG(sale_date) OVER (ORDER BY sale_date)`
**4. Diagram:**

```
INPUT (daily_sales)             OUTPUT (Gap Detection)
┌───────┬──────┐                ┌───────┬────────────┬─────────────┐
│ Date  │ Rev  │                │ Date  │ Prev_Date  │ Days_Diff   │
├───────┼──────┤                ├───────┼────────────┼─────────────┤
│ 10-02 │ 200  │                │ 10-02 │ 10-01      │ 1           │
├───────┼──────┤                ├───────┼────────────┼─────────────┤
│ 10-03 │ 100  │◀─┐       ┌────▶│ 10-03 │ 10-02      │ 1           │
├───────┼──────┤  │(diff = 2)   ├───────┼────────────┼─────────────┤
│ 10-05 │ 300  │◀─┴── CURRENT ─▶│ 10-05 │ 10-03      │ 2 ◀ GAP!    │
└───────┴──────┘                └───────┴────────────┴─────────────┘

```

**5. Query:**

```
WITH DateDiffs AS (
    SELECT 
        sale_date, 
        LAG(sale_date) OVER (ORDER BY sale_date) AS prev_date
    FROM daily_sales
)
SELECT 
    sale_date,
    prev_date,
    -- PostgreSQL date subtraction yields an integer of days
    (sale_date - prev_date) AS days_since_last_sale,
    CASE 
        WHEN (sale_date - prev_date) > 1 THEN 'GAP DETECTED'
        ELSE 'Consecutive'
    END AS sequence_status
FROM DateDiffs
WHERE prev_date IS NOT NULL;

```

**6. Output:**

| sale_date | prev_date | days_since_last_sale | sequence_status | 
| ----- | ----- | ----- | ----- | 
| 2023-10-02 | 2023-10-01 | 1 | Consecutive | 
| 2023-10-03 | 2023-10-02 | 1 | Consecutive | 
| 2023-10-05 | 2023-10-03 | 2 | GAP DETECTED | 
| 2023-10-06 | 2023-10-05 | 1 | Consecutive | 

**7. How it works:**

1. `LAG()` retrieves the date of the previous chronological row.

2. We subtract the two dates. If the data is truly consecutive, the difference will always be 1.

3. Any difference > 1 indicates a missing record (a gap) in the sequence.

**8. Variations:**

* **Detect Change in Value (Pattern #39):** Instead of math, use a boolean check: `CASE WHEN event_type != LAG(event_type) THEN 'Changed' ELSE 'Same' END`.

**9. Pitfalls:**

* Date subtraction rules vary heavily by SQL dialect. In PostgreSQL, `date - date` = `integer` (days). Subtracting `timestamps` yields an `interval`.

* *Oracle Note:* Oracle `date - date` also yields an integer of days.

**10. Practice:**

* **Easy:** Detect if a user in `user_events` changed their `event_type` from the previous row.

* **Medium:** Find the start date and end date of the gap in `daily_sales`.

* **Hard:** Using the gap logic, filter the table to only return rows that are part of a continuous consecutive sequence (no gaps immediately before).

```
-- Easy
SELECT user_id, event_time, event_type, 
       CASE WHEN event_type != LAG(event_type) OVER(PARTITION BY user_id ORDER BY event_time) THEN 'Changed' ELSE 'Same' END as status 
FROM user_events;

-- Medium
WITH Diffs AS (SELECT sale_date, LAG(sale_date) OVER(ORDER BY sale_date) as prev_date FROM daily_sales)
SELECT prev_date + 1 as gap_start, sale_date - 1 as gap_end FROM Diffs WHERE (sale_date - prev_date) > 1;

-- Hard
WITH Diffs AS (SELECT sale_date, revenue, sale_date - LAG(sale_date) OVER(ORDER BY sale_date) as diff FROM daily_sales)
SELECT * FROM Diffs WHERE diff = 1;

```

**11. Interview one-liner:** "To find gaps or track consecutive streaks, I use LAG to check the adjacent row's timestamp; any difference greater than the base increment signals a sequence break."
**12. Self-check:**

* *Q: How could I find consecutive streaks of 3 days?* A: Use `LAG(sale_date, 2)`. If `sale_date - LAG(sale_date, 2) = 2`, you have a 3-day streak.

### #42 Sessionization -> `LAG()` + `SUM()`

**1. One-line idea:** Group continuous event logs into distinct "sessions" by creating a dynamic session ID that increments every time the inactivity gap between events exceeds a set threshold (e.g., 30 minutes).
**2. Memory hook:** The Reset Button — every long pause starts a new chapter.
**3. Syntax:** `SUM(is_new_session_flag) OVER (PARTITION BY user_id ORDER BY event_time)`
**4. Diagram:**

```
INPUT (user 101 events)       1. FIND GAP (>30m = flag)    2. CUMULATIVE SUM (Session ID)
┌───────┬────────────┐        ┌───────┬──────┬──────┐      ┌───────┬─────────┐
│ ID    │ Time       │        │ Time  │ Diff │ Flag │      │ Time  │ Sess_ID │
├───────┼────────────┤        ├───────┼──────┼──────┤      ├───────┼─────────┤
│ 1     │ 08:00      │        │ 08:00 │ NULL │ 1    │────▶ │ 08:00 │ 1       │
├───────┼────────────┤        ├───────┼──────┼──────┤      ├───────┼─────────┤
│ 2     │ 08:05      │        │ 08:05 │ 5m   │ 0    │────▶ │ 08:05 │ 1       │
├───────┼────────────┤        ├───────┼──────┼──────┤      ├───────┼─────────┤
│ 4     │ 14:00      │        │ 14:00 │ 5hrs │ 1    │────▶ │ 14:00 │ 2 ◀ NEW!│
└───────┴────────────┘        └───────┴──────┴──────┘      └───────┴─────────┘

```

**5. Query:**

```
WITH TimeDifferences AS (
    SELECT 
        event_id, user_id, event_time, event_type,
        -- Get time diff. PG Timestamp subtraction yields an interval.
        (event_time - LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time)) AS time_since_last
    FROM user_events
    -- Removing the exact duplicate for cleaner output
    WHERE event_id != 3 
),
SessionFlags AS (
    SELECT *,
        -- Flag 1 if it's the first event OR if the gap is > 30 minutes
        CASE 
            WHEN time_since_last IS NULL THEN 1 
            WHEN time_since_last > INTERVAL '30 minutes' THEN 1 
            ELSE 0 
        END AS new_session_flag
    FROM TimeDifferences
)
SELECT 
    user_id, event_time, event_type,
    -- A running total of the flags creates a unique session integer!
    SUM(new_session_flag) OVER (
        PARTITION BY user_id 
        ORDER BY event_time
    ) AS session_id
FROM SessionFlags;

```

**6. Output:**

| user_id | event_time | event_type | session_id | 
| ----- | ----- | ----- | ----- | 
| 101 | 2023-11-01 08:00:00 | login | 1 | 
| 101 | 2023-11-01 08:05:00 | click | 1 | 
| 101 | 2023-11-01 14:00:00 | login | 2 | 
| 102 | 2023-11-01 09:00:00 | login | 1 | 
| 102 | 2023-11-01 09:01:00 | logout | 1 | 

*(User 101 has two distinct sessions. User 102 has one).*

**7. How it works:**

1. **Time Diffs:** `LAG` finds the interval between current and previous event.

2. **Flags:** `CASE` checks if the interval exceeds the threshold (30 mins). If yes, return 1. Else 0. (Always return 1 for the very first event where interval is NULL).

3. **Session ID:** We do a Running Total (`SUM() OVER`) on the flags. Every time a `0` occurs, the sum stays the same (same session). Every time a `1` occurs, the sum increments, generating a new distinct ID.

**8. Variations:**

* Use the resulting `session_id` to aggregate data: `SELECT user_id, session_id, COUNT(*) as actions, MIN(event_time), MAX(event_time) FROM (query) GROUP BY user_id, session_id`.

**9. Pitfalls:**

* *Oracle Note:* In Oracle, subtracting `TIMESTAMP` columns yields an `INTERVAL DAY TO SECOND`, so the syntax is `time_since_last > INTERVAL '30' MINUTE`.

**10. Practice:**

* **Easy:** Write the step 1 query to find the interval between events for user 102.

* **Medium:** Change the threshold to only create a new session if the gap is greater than 10 hours.

* **Hard:** Using the `session_id` logic above, calculate the total length (duration) of Session 1 for User 101.

```
-- Easy
SELECT event_time - LAG(event_time) OVER(ORDER BY event_time) FROM user_events WHERE user_id = 102;

-- Medium
-- Change the CASE condition to: WHEN time_since_last > INTERVAL '10 hours' THEN 1

-- Hard
WITH SessionData AS ( /* Full query from step 5 */ )
SELECT MAX(event_time) - MIN(event_time) as session_duration 
FROM SessionData 
WHERE user_id = 101 AND session_id = 1;

```

**11. Interview one-liner:** "To sessionize time-series data, I cascade three window functions: LAG to get the time difference, CASE to flag threshold breaches with a 1, and a cumulative SUM of those flags to generate an incrementing session ID."
**12. Self-check:**

* *Q: Why use `SUM()` over `ROW_NUMBER()` for the final session ID?* A: `ROW_NUMBER()` would assign a new ID to *every single row*. `SUM()` only increases the ID when the threshold flag (1) is triggered.

## Final Deliverables: Cheat Sheet, Diagrams & Interview Prep

### 1. Decision Flowchart: Which Window Function?

When facing a new SQL problem, follow this logic tree to pick the right function.

```
┌────────────────────────────────────────────────────────┐
│                   WHAT IS THE GOAL?                    │
└────────┬───────────────────────────────────────────────┘
         │
         ├─▶ Aggregate data over a timeline?
         │   ├─▶ Running Total / Cumulative ─────────────▶ SUM() / COUNT()
         │   └─▶ Moving Average (e.g. Last 7 Days) ──────▶ AVG() OVER(RANGE...)
         │
         ├─▶ Deduplicate or Rank rows?
         │   ├─▶ Need strictly unique sequence? ─────────▶ ROW_NUMBER()
         │   ├─▶ Want ties to have the same rank? ───────▶ RANK()
         │   └─▶ Need Nth highest with NO gaps? ─────────▶ DENSE_RANK()
         │
         ├─▶ Fetch a value from another row?
         │   ├─▶ N rows before or after? ────────────────▶ LAG() / LEAD()
         │   ├─▶ The absolute first/last in a group? ────▶ FIRST_VALUE() / LAST_VALUE()
         │   └─▶ A specific positional row (e.g. 2nd)? ──▶ NTH_VALUE()
         │
         └─▶ Distribute or bucket data?
             ├─▶ Split into N equal buckets? ────────────▶ NTILE()
             └─▶ Calculate percentile score? ────────────▶ PERCENT_RANK() / CUME_DIST()

```

### 2. Frame Behavior: ROWS vs RANGE

The most dangerous default in SQL is the `ORDER BY` default frame: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Look at how `RANGE` handles tied values (like multiple sales on the same date) versus `ROWS`.

```
INPUT (Values: 10, 20, 20, 30)

 ROWS (Physical row counting)       RANGE (Logical value grouping)
┌──────┬───────────────┐           ┌──────┬───────────────┐
│ Val  │ SUM() OVER    │           │ Val  │ SUM() OVER    │
├──────┼───────────────┤           ├──────┼───────────────┤
│ 10   │ 10            │           │ 10   │ 10            │
├──────┼───────────────┤           ├──────┼───────────────┤
│ 20   │ 30            │           │ 20   │ 50            │ ◀ Ties processed
├──────┼───────────────┤           ├──────┼───────────────┤
│ 20   │ 50            │           │ 20   │ 50            │ ◀ together!
├──────┼───────────────┤           ├──────┼───────────────┤
│ 30   │ 80            │           │ 30   │ 80            │
└──────┴───────────────┘           └──────┴───────────────┘

```

**Golden Rule:** If you want a strict row-by-row increment even on ties, you MUST use `ROWS` or add a unique tie-breaker to your `ORDER BY` clause. If analyzing time-series data with gaps, always use `RANGE` with an `INTERVAL`.

### 3. The Big Three: Ranking Side-by-Side

```
INPUT: Salaries [100k, 100k, 90k]

┌────────┬─────────────┬─────────────┬─────────────┐
│ Salary │ ROW_NUMBER()│ RANK()      │ DENSE_RANK()│
├────────┼─────────────┼─────────────┼─────────────┤
│ 100k   │ 1           │ 1           │ 1           │
├────────┼─────────────┼─────────────┼─────────────┤
│ 100k   │ 2           │ 1           │ 1           │
├────────┼─────────────┼─────────────┼─────────────┤
│ 90k    │ 3           │ 3 (Gap!)    │ 2 (No Gap)  │
└────────┴─────────────┴─────────────┴─────────────┘

```

### 4. The 50-Pattern Cheat Sheet

| \# | Pattern Name | Function | Typical Window Frame Snippet | 
| ----- | ----- | ----- | ----- | 
| 1-3 | Running Total/Avg/Count | `SUM/AVG/COUNT()` | `OVER (ORDER BY date)` *(Default RANGE)* | 
| 4-5 | Prev/Next Row | `LAG/LEAD(col, 1)` | `OVER (ORDER BY date)` *(No frame allowed)* | 
| 6-7 | Prev/Next N Rows | `LAG/LEAD(col, N)` | `OVER (ORDER BY date)` *(No frame allowed)* | 
| 8-11 | First/Latest/Top N Row(s) | `ROW_NUMBER()` | `OVER (PARTITION BY group ORDER BY val DESC)` | 
| 12, 14 | Rank / Top N (with ties) | `RANK()` | `OVER (PARTITION BY group ORDER BY val DESC)` | 
| 13, 15 | Dense Rank / No Gaps | `DENSE_RANK()` | `OVER (PARTITION BY group ORDER BY val DESC)` | 
| 16-17 | Nth Highest/Lowest | `DENSE_RANK()` | `OVER (ORDER BY val DESC/ASC)` | 
| 18 | Percent Rank | `PERCENT_RANK()` | `OVER (ORDER BY val)` | 
| 19 | Cumulative Dist | `CUME_DIST()` | `OVER (ORDER BY val)` | 
| 20 | Bucket Data (Quartiles) | `NTILE(N)` | `OVER (ORDER BY val)` | 
| 21-25 | Moving Sum/Avg/Min/Max | `SUM/AVG()` | `OVER (ORDER BY date ROWS BETWEEN N PRECEDING AND CURRENT ROW)` | 
| 26 | First Value | `FIRST_VALUE()` | `OVER (ORDER BY date)` *(Default frame works)* | 
| 27 | Last Value | `LAST_VALUE()` | `OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)` | 
| 28 | Nth Positional Value | `NTH_VALUE(col, N)` | `OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)` | 
| 29-30 | Ignore Nulls First/Last | `FIRST_VALUE() IGNORE NULLS` | *(Same frame as standard First/Last)* | 
| 31-34 | Cumulative Metrics | `SUM/MIN/MAX()` | `OVER (ORDER BY date)` | 
| 35-37 | YoY / MoM / DoD Growth | `LAG()` | `OVER (PARTITION BY entity ORDER BY date)` | 
| 38 | Compare Next | `LEAD()` | `OVER (ORDER BY date)` | 
| 39 | Detect Value Change | `LAG()` | `OVER (PARTITION BY entity ORDER BY date)` | 
| 40-41 | Consecutive Dates / Gaps | `LAG()` | `OVER (ORDER BY date)` *(Diff current vs LAG date)* | 
| 42 | Sessionization | `LAG()` then `SUM()` | 1\. Find time gaps. 2. `SUM(gap_flag) OVER(ORDER BY time)` | 
| 43-45 | Deduplicate (Keep 1/None) | `ROW_NUMBER()` | `OVER (PARTITION BY dupe_cols ORDER BY tie_breaker)` | 
| 46-47 | Compute Row Differences | `LAG/LEAD()` | `col - LAG(col) OVER(ORDER BY date)` | 
| 48-50 | Rank within Partition | `RANK/DENSE_RANK()` | `OVER (PARTITION BY group ORDER BY val)` | 

### 5. Common Mistakes Checklist

* \[ \] **The Missing `ORDER BY` in Totals:** Using `SUM() OVER(PARTITION BY dept)` without an `ORDER BY` gives you the grand total on every row, not a running total.

* \[ \] **The `LAST_VALUE` Trap:** Forgetting to add `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`. Without it, the frame ends at the current row, making the "last value" just the current row.

* \[ \] **Filtering in the `WHERE` Clause:** You cannot write `WHERE ROW_NUMBER() = 1`. Window functions evaluate *after* the `WHERE` clause. Always wrap them in a CTE (Common Table Expression) or Subquery.

* \[ \] **`NTILE` Math:** Thinking `NTILE` puts the exact same value in the same bucket. It doesn't. It splits ties ruthlessly to satisfy the math.

* \[ \] **Wrong Nth Highest Function:** Using `ROW_NUMBER` or `NTH_VALUE` for "2nd Highest Salary". If the top two salaries are ties (100k, 100k), those functions return 100k. `DENSE_RANK` guarantees the 2nd distinct mathematical value.

### 6. 25 Rapid-Fire Interview Questions

**1. What is the difference between `RANK` and `DENSE_RANK`?**
`RANK` leaves numerical gaps after ties (1, 1, 3). `DENSE_RANK` does not (1, 1, 2).

**2. How do you find the 3rd highest salary?**
Use a CTE with `DENSE_RANK() OVER(ORDER BY salary DESC)` and filter for rank = 3.

**3. What does `PARTITION BY` do?**
It divides the result set into distinct groups, resetting the window function's calculation at the start of each new group.

**4. What happens if you omit `PARTITION BY`?**
The window function treats the entire result set as a single continuous partition.

**5. What is the default window frame if you use `ORDER BY`?**
`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.

**6. Can you use `LAG()` inside a `WHERE` clause?**
No, window functions are executed in the `SELECT` or `ORDER BY` phase. You must use a CTE/Subquery.

**7. How do you remove duplicate rows keeping the latest?**
CTE with `ROW_NUMBER() OVER(PARTITION BY duplicate_columns ORDER BY timestamp DESC) as rn`, then `WHERE rn = 1`.

**8. What is the difference between `ROWS` and `RANGE`?**
`ROWS` evaluates literal physical row counts. `RANGE` evaluates logical values (grouping tied values together).

**9. How do you calculate Month-over-Month growth?**
`(revenue - LAG(revenue) OVER(ORDER BY month)) / LAG(revenue) OVER(ORDER BY month)`.

**10. Why is my `LAST_VALUE` just returning the current row's value?**
Because the default frame ends at `CURRENT ROW`. You must specify `UNBOUNDED FOLLOWING`.

**11. Does `COUNT(column_name) OVER()` count NULLs?**
No, it ignores NULLs in that column. `COUNT(*) OVER()` counts every row including NULLs.

**12. How do you write a 7-day moving average?**
`AVG(val) OVER(ORDER BY date RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW)`.

**13. Why use `RANGE` with an `INTERVAL` instead of `ROWS 6 PRECEDING` for a 7-day average?**
Because if a day is missing from the dataset, `ROWS` will unfairly pull in data from 8 or 9 days ago to fill the quota. `RANGE` respects calendar dates.

**14. What does `NTILE(4)` do?**
Divides the ordered dataset into 4 roughly equal groups (quartiles).

**15. If I have 10 rows and use `NTILE(3)`, how are they distributed?**
4, 3, 3. The remainder is distributed top-down.

**16. What is the difference between `PERCENT_RANK` and `CUME_DIST`?**
`PERCENT_RANK` starts at 0.0 and looks at relative rank. `CUME_DIST` starts > 0 and calculates the fraction of total rows less than or equal to the current row.

**17. How do you sessionize web logs?**
Use `LAG` to find the time gap between events. Use a `CASE` to output `1` if the gap exceeds the timeout. Use a running `SUM` of those 1s to create a Session ID.

**18. What happens if you use `LEAD()` on the very last row?**
It returns `NULL` (or the default value if you specified one, like `LEAD(col, 1, 0)`).

**19. How do you find a gap in sequential dates?**
`sale_date - LAG(sale_date) OVER(ORDER BY sale_date)`. If the result is > 1, there is a gap.

**20. Can you partition by multiple columns?**
Yes, e.g., `PARTITION BY department_id, job_title`.

**21. Can you have multiple window functions with different partitions in the same SELECT?**
Yes, each window function operates completely independently.

**22. How is `NTH_VALUE` different from `LAG`/`LEAD`?**
`LAG`/`LEAD` are relative to the current row (e.g., 2 rows before me). `NTH_VALUE` is absolute to the frame (e.g., the 2nd row from the very top, regardless of where I am).

**23. Are window functions faster than self-joins?**
Usually, yes. They require a single pass/sort over the data, whereas self-joins create massive Cartesian products.

**24. Can a window function reduce the number of rows returned by a query?**
No. Unlike `GROUP BY`, window functions append data to the existing rows without collapsing them.

**25. If two users click a button at the exact same millisecond, and you use `ROW_NUMBER() OVER(ORDER BY time)`, what happens?**
The database arbitrarily assigns 1 and 2. To fix this non-determinism, always add a unique secondary sort key, e.g., `ORDER BY time, user_id`.