# SQL Fundamentals

## What is SQL?

SQL (Structured Query Language) is used to manage and query relational databases. Data is stored in **tables** (rows and columns), and SQL lets you create, read, update, and delete that data.

---

## 1. Core Concepts

| Term | Meaning |
|------|---------|
| **Database** | A collection of related tables |
| **Table** | A grid of rows and columns (like a spreadsheet) |
| **Row / Record** | A single entry in a table |
| **Column / Field** | An attribute of the data |
| **Primary Key** | A unique identifier for each row |
| **Foreign Key** | A column that references a primary key in another table |

---

## 2. Data Types

```sql
INT          -- whole numbers
DECIMAL(p,s) -- decimal numbers
VARCHAR(n)   -- variable-length text (max n chars)
CHAR(n)      -- fixed-length text
TEXT         -- long text
DATE         -- YYYY-MM-DD
BOOLEAN      -- TRUE / FALSE
```

---

## 3. Creating a Database & Table

```sql
CREATE DATABASE school;
USE school;  -- or: \c school in PostgreSQL

CREATE TABLE students (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    name     VARCHAR(100) NOT NULL,
    age      INT,
    grade    CHAR(1),
    enrolled DATE
);
```

---

## 4. Inserting Data

```sql
INSERT INTO students (name, age, grade, enrolled)
VALUES ('Alice', 20, 'A', '2024-09-01');

INSERT INTO students (name, age, grade, enrolled)
VALUES ('Bob', 22, 'B', '2024-09-01'),
       ('Carol', 21, 'A', '2023-09-01');
```

---

## 5. Querying Data — `SELECT`

```sql
-- All columns
SELECT * FROM students;

-- Specific columns
SELECT name, age FROM students;

-- With a condition
SELECT * FROM students WHERE grade = 'A';

-- Multiple conditions
SELECT * FROM students WHERE age > 20 AND grade = 'B';

-- Pattern matching
SELECT * FROM students WHERE name LIKE 'A%';  -- starts with A

-- Sort results
SELECT * FROM students ORDER BY age DESC;

-- Limit results
SELECT * FROM students LIMIT 5;
```

---

## 6. Updating & Deleting

```sql
-- Update a record
UPDATE students SET grade = 'A' WHERE name = 'Bob';

-- Delete a record
DELETE FROM students WHERE id = 2;

-- ⚠️ Without WHERE, ALL rows are affected!
```

---

## 7. Aggregate Functions

```sql
SELECT COUNT(*)   FROM students;   -- number of rows
SELECT AVG(age)   FROM students;   -- average age
SELECT MAX(age)   FROM students;   -- oldest
SELECT MIN(age)   FROM students;   -- youngest
SELECT SUM(age)   FROM students;   -- sum of ages
```

---

## 8. `GROUP BY` and `HAVING`

```sql
-- Count students per grade
SELECT grade, COUNT(*) AS total
FROM students
GROUP BY grade;

-- Only show grades with more than 1 student
SELECT grade, COUNT(*) AS total
FROM students
GROUP BY grade
HAVING COUNT(*) > 1;
```

> **Rule:** `WHERE` filters rows *before* grouping; `HAVING` filters *after* grouping.

---

## 9. Joins — Combining Tables

```sql
CREATE TABLE courses (
    id      INT PRIMARY KEY,
    title   VARCHAR(100),
    teacher VARCHAR(100)
);

CREATE TABLE enrollments (
    student_id INT,
    course_id  INT,
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id)  REFERENCES courses(id)
);
```

### Types of Joins

```sql
-- INNER JOIN: only matching rows in both tables
SELECT students.name, courses.title
FROM enrollments
INNER JOIN students ON enrollments.student_id = students.id
INNER JOIN courses  ON enrollments.course_id  = courses.id;

-- LEFT JOIN: all rows from left table + matches from right
SELECT students.name, courses.title
FROM students
LEFT JOIN enrollments ON students.id = enrollments.student_id
LEFT JOIN courses     ON enrollments.course_id = courses.id;
```

| Join Type | Returns |
|-----------|---------|
| `INNER JOIN` | Only rows with matches in **both** tables |
| `LEFT JOIN` | All from left + matched from right (NULL if no match) |
| `RIGHT JOIN` | All from right + matched from left |
| `FULL JOIN` | All rows from both tables |

---

## 10. Subqueries

```sql
-- Students older than the average age
SELECT name FROM students
WHERE age > (SELECT AVG(age) FROM students);
```

---

## 11. Modifying Table Structure

```sql
ALTER TABLE students ADD COLUMN email VARCHAR(200);
ALTER TABLE students DROP COLUMN grade;
ALTER TABLE students RENAME COLUMN name TO full_name;

DROP TABLE students;     -- delete entire table
TRUNCATE TABLE students; -- delete all rows, keep structure
```

---

## 12. Indexes & Constraints

```sql
-- Speed up queries on a column
CREATE INDEX idx_name ON students(name);

-- Constraints
NOT NULL         -- value must be provided
UNIQUE           -- no duplicates allowed
DEFAULT 'X'      -- fallback if no value given
CHECK (age >= 18) -- custom validation rule
```

---

## 13. Advanced SELECT — DISTINCT, Aliases, CASE

```sql
-- Remove duplicate results
SELECT DISTINCT grade FROM students;

-- Column alias
SELECT name AS student_name, age AS years_old FROM students;

-- Table alias (especially useful in joins)
SELECT s.name, c.title
FROM students AS s
JOIN enrollments AS e ON s.id = e.student_id
JOIN courses     AS c ON e.course_id = c.id;

-- Computed column
SELECT name, age, age + 1 AS next_year_age FROM students;

-- CASE expression (like if/else)
SELECT name, grade,
    CASE grade
        WHEN 'A' THEN 'Excellent'
        WHEN 'B' THEN 'Good'
        WHEN 'C' THEN 'Average'
        ELSE 'Needs Improvement'
    END AS performance
FROM students;

-- Searched CASE (more flexible)
SELECT name, age,
    CASE
        WHEN age < 20 THEN 'Teen'
        WHEN age BETWEEN 20 AND 24 THEN 'Young Adult'
        ELSE 'Adult'
    END AS age_group
FROM students;
```

---

## 14. NULL Handling

> `NULL` means **unknown / missing**. It is NOT zero, NOT empty string.

```sql
-- Check for NULL
SELECT * FROM students WHERE email IS NULL;
SELECT * FROM students WHERE email IS NOT NULL;

-- COALESCE: return first non-NULL value
SELECT name, COALESCE(email, 'No Email') AS contact
FROM students;

-- NULLIF: return NULL if two values are equal (prevents divide-by-zero)
SELECT NULLIF(score, 0) FROM results; -- returns NULL instead of 0

-- NULL in arithmetic → always produces NULL
SELECT age + NULL FROM students;  -- NULL

-- NULL in comparisons → always UNKNOWN (not TRUE or FALSE)
-- ❌ This will NOT work:  WHERE email = NULL
-- ✅ Use:                  WHERE email IS NULL
```

| Expression | Result |
|------------|--------|
| `NULL = NULL` | UNKNOWN (not TRUE) |
| `NULL IS NULL` | TRUE |
| `NULL + 5` | NULL |
| `COALESCE(NULL, 'x')` | `'x'` |

---

## 15. Set Operations

All set operations require the **same number of columns and compatible types**.

```sql
-- UNION: combine results, remove duplicates
SELECT name FROM students
UNION
SELECT name FROM alumni;

-- UNION ALL: combine results, keep duplicates (faster)
SELECT name FROM students
UNION ALL
SELECT name FROM alumni;

-- INTERSECT: only rows that appear in BOTH results
SELECT name FROM students
INTERSECT
SELECT name FROM scholarship_recipients;

-- EXCEPT / MINUS: rows in first set but NOT in second
SELECT name FROM students
EXCEPT
SELECT name FROM expelled;
```

| Operation | Meaning |
|-----------|---------|
| `UNION` | A ∪ B (no duplicates) |
| `UNION ALL` | A + B (with duplicates) |
| `INTERSECT` | A ∩ B |
| `EXCEPT` | A − B |

---

## 16. Advanced Joins

```sql
-- SELF JOIN: join a table to itself
-- e.g., employees and their managers (same table)
CREATE TABLE employees (
    id         INT PRIMARY KEY,
    name       VARCHAR(100),
    manager_id INT  -- references employees.id
);

SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;

-- CROSS JOIN: every combination of rows (Cartesian product)
SELECT s.name, c.title
FROM students s
CROSS JOIN courses c;
-- If students has 3 rows and courses has 4 → result has 12 rows

-- FULL OUTER JOIN: all rows from both tables
SELECT s.name, c.title
FROM students s
FULL OUTER JOIN enrollments e ON s.id = e.student_id
FULL OUTER JOIN courses c     ON e.course_id = c.id;
```

---

## 17. Subqueries — Deep Dive

```sql
-- Scalar subquery (returns one value)
SELECT name, age,
       (SELECT AVG(age) FROM students) AS avg_age
FROM students;

-- Row subquery in WHERE with IN
SELECT name FROM students
WHERE id IN (SELECT student_id FROM enrollments WHERE course_id = 3);

-- Correlated subquery (references outer query)
-- Students whose age is above their grade's average
SELECT s1.name, s1.age, s1.grade
FROM students s1
WHERE s1.age > (
    SELECT AVG(s2.age) FROM students s2
    WHERE s2.grade = s1.grade
);

-- EXISTS: check if subquery returns any rows
SELECT name FROM students s
WHERE EXISTS (
    SELECT 1 FROM enrollments e WHERE e.student_id = s.id
);

-- NOT EXISTS
SELECT name FROM students s
WHERE NOT EXISTS (
    SELECT 1 FROM enrollments e WHERE e.student_id = s.id
);
```

---

## 18. Window Functions

Window functions compute values **across a set of rows related to the current row** without collapsing them into one row (unlike GROUP BY).

```sql
-- Syntax
function_name() OVER (
    PARTITION BY column   -- divide rows into groups
    ORDER BY column       -- order within each group
    ROWS/RANGE frame      -- optional: define window frame
)
```

### Ranking Functions

```sql
SELECT name, grade, age,
    ROW_NUMBER() OVER (ORDER BY age DESC)               AS row_num,
    RANK()       OVER (ORDER BY age DESC)               AS rank,
    DENSE_RANK() OVER (ORDER BY age DESC)               AS dense_rank,
    NTILE(4)     OVER (ORDER BY age)                    AS quartile
FROM students;
```

| Function | Behaviour on Ties |
|----------|------------------|
| `ROW_NUMBER()` | Always unique sequential numbers |
| `RANK()` | Ties get same rank, next rank skips |
| `DENSE_RANK()` | Ties get same rank, next rank does NOT skip |
| `NTILE(n)` | Divides rows into n equal buckets |

### Aggregate Window Functions

```sql
SELECT name, grade, age,
    AVG(age) OVER (PARTITION BY grade) AS avg_age_in_grade,
    SUM(age) OVER ()                   AS total_age,
    COUNT(*) OVER (PARTITION BY grade) AS classmates
FROM students;
```

### Navigation Functions

```sql
SELECT name, age,
    LAG(age, 1)  OVER (ORDER BY id) AS prev_student_age,
    LEAD(age, 1) OVER (ORDER BY id) AS next_student_age,
    FIRST_VALUE(name) OVER (PARTITION BY grade ORDER BY age) AS youngest_in_grade,
    LAST_VALUE(name)  OVER (PARTITION BY grade ORDER BY age
                            ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
                                                            AS oldest_in_grade
FROM students;
```

---

## 19. Common Table Expressions (CTEs)

CTEs are **named temporary result sets** defined with `WITH`. They improve readability and can be referenced multiple times.

```sql
-- Basic CTE
WITH honor_students AS (
    SELECT id, name, grade
    FROM students
    WHERE grade = 'A'
)
SELECT hs.name, c.title
FROM honor_students hs
JOIN enrollments e ON hs.id = e.student_id
JOIN courses     c ON e.course_id = c.id;

-- Multiple CTEs
WITH
top_students AS (
    SELECT id, name FROM students WHERE grade = 'A'
),
popular_courses AS (
    SELECT course_id, COUNT(*) AS enrollments
    FROM enrollments
    GROUP BY course_id
    HAVING COUNT(*) > 5
)
SELECT ts.name, pc.course_id
FROM top_students ts
JOIN enrollments e  ON ts.id = e.student_id
JOIN popular_courses pc ON e.course_id = pc.course_id;
```

### Recursive CTE

```sql
-- Generate a number series 1–10
WITH RECURSIVE counter(n) AS (
    SELECT 1                    -- base case
    UNION ALL
    SELECT n + 1 FROM counter   -- recursive case
    WHERE n < 10
)
SELECT n FROM counter;

-- Traverse an employee hierarchy
WITH RECURSIVE org_chart AS (
    SELECT id, name, manager_id, 0 AS depth
    FROM employees
    WHERE manager_id IS NULL  -- top-level (CEO)

    UNION ALL

    SELECT e.id, e.name, e.manager_id, oc.depth + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT depth, name FROM org_chart ORDER BY depth, name;
```

---

## 20. Views

A **view** is a saved SELECT query treated like a virtual table. It does not store data (usually).

```sql
-- Create a view
CREATE VIEW active_enrollments AS
SELECT s.name AS student, c.title AS course, c.teacher
FROM enrollments e
JOIN students s ON e.student_id = s.id
JOIN courses  c ON e.course_id  = c.id;

-- Use it like a table
SELECT * FROM active_enrollments WHERE teacher = 'Dr. Smith';

-- Update a view
CREATE OR REPLACE VIEW active_enrollments AS
SELECT s.name, c.title
FROM enrollments e
JOIN students s ON e.student_id = s.id
JOIN courses  c ON e.course_id  = c.id;

-- Drop a view
DROP VIEW active_enrollments;
```

> **Materialized Views** (PostgreSQL/Oracle) store the query result physically and can be refreshed:
> ```sql
> CREATE MATERIALIZED VIEW mv_enrollments AS
> SELECT ...;
>
> REFRESH MATERIALIZED VIEW mv_enrollments;
> ```

---

## 21. Transactions & ACID

A **transaction** is a group of SQL statements that execute as a single unit.

### ACID Properties

| Property | Meaning |
|----------|---------|
| **Atomicity** | All or nothing — if one step fails, the whole transaction rolls back |
| **Consistency** | The database moves from one valid state to another |
| **Isolation** | Concurrent transactions don't interfere with each other |
| **Durability** | Once committed, changes survive crashes |

```sql
-- Standard transaction
BEGIN;  -- or START TRANSACTION;

    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;

COMMIT;  -- make changes permanent

-- On error, undo everything
ROLLBACK;

-- Savepoints (partial rollback)
BEGIN;
    INSERT INTO orders VALUES (1, 'Laptop');
    SAVEPOINT before_item;
    INSERT INTO order_items VALUES (1, 'Accessory');
    ROLLBACK TO before_item;  -- undo only the last insert
COMMIT;
```

### Isolation Levels

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Levels (weakest → strongest):
-- READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE
```

| Level | Dirty Read | Non-repeatable Read | Phantom Read |
|-------|-----------|---------------------|--------------|
| READ UNCOMMITTED | ✅ possible | ✅ possible | ✅ possible |
| READ COMMITTED | ❌ prevented | ✅ possible | ✅ possible |
| REPEATABLE READ | ❌ | ❌ prevented | ✅ possible |
| SERIALIZABLE | ❌ | ❌ | ❌ prevented |

---

## 22. Stored Procedures & Functions

### Stored Procedure (MySQL syntax)

```sql
DELIMITER $$

CREATE PROCEDURE enroll_student(IN p_student_id INT, IN p_course_id INT)
BEGIN
    -- Check if already enrolled
    IF NOT EXISTS (
        SELECT 1 FROM enrollments
        WHERE student_id = p_student_id AND course_id = p_course_id
    ) THEN
        INSERT INTO enrollments (student_id, course_id)
        VALUES (p_student_id, p_course_id);
    END IF;
END$$

DELIMITER ;

-- Call it
CALL enroll_student(3, 7);

-- Drop it
DROP PROCEDURE enroll_student;
```

### User-Defined Function

```sql
DELIMITER $$

CREATE FUNCTION get_grade_label(g CHAR(1)) RETURNS VARCHAR(20)
    DETERMINISTIC
BEGIN
    RETURN CASE g
        WHEN 'A' THEN 'Excellent'
        WHEN 'B' THEN 'Good'
        ELSE 'Average'
    END;
END$$

DELIMITER ;

-- Use in a query
SELECT name, get_grade_label(grade) AS label FROM students;
```

---

## 23. Triggers

A **trigger** fires automatically before or after a DML event (INSERT / UPDATE / DELETE).

```sql
-- Log every deletion into an audit table
CREATE TABLE audit_log (
    action     VARCHAR(10),
    student_id INT,
    deleted_at DATETIME
);

DELIMITER $$

CREATE TRIGGER before_student_delete
BEFORE DELETE ON students
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (action, student_id, deleted_at)
    VALUES ('DELETE', OLD.id, NOW());
END$$

DELIMITER ;

-- NEW.col  → new value (INSERT/UPDATE)
-- OLD.col  → old value (UPDATE/DELETE)
```

| Timing | Event | Use Case |
|--------|-------|----------|
| `BEFORE INSERT` | INSERT | Validate or transform data before saving |
| `AFTER INSERT` | INSERT | Log new records, update counters |
| `BEFORE UPDATE` | UPDATE | Enforce business rules |
| `AFTER DELETE` | DELETE | Audit trail |

---

## 24. Normalization

Normalization eliminates redundancy and ensures data integrity.

### Normal Forms

| Form | Rule |
|------|------|
| **1NF** | No repeating groups; each cell holds one atomic value; has a primary key |
| **2NF** | 1NF + no partial dependency (every non-key column depends on the *whole* primary key) |
| **3NF** | 2NF + no transitive dependency (non-key columns depend only on the primary key, not on other non-key columns) |
| **BCNF** | Stronger 3NF: every determinant is a candidate key |

### Example — Breaking Down to 3NF

**Before (violates 2NF):**

| student_id | course_id | student_name | course_title |
|-----------|-----------|--------------|--------------|
| 1 | 10 | Alice | Math |
| 1 | 11 | Alice | Science |

- `student_name` depends only on `student_id` (partial dependency)
- `course_title` depends only on `course_id` (partial dependency)

**After 3NF:**

```
students(student_id PK, student_name)
courses(course_id PK, course_title)
enrollments(student_id FK, course_id FK)
```

---

## 25. Indexes — Deep Dive

```sql
-- Single-column index
CREATE INDEX idx_age ON students(age);

-- Composite (multi-column) index
-- Useful when you filter/sort by both columns together
CREATE INDEX idx_grade_age ON students(grade, age);

-- Unique index (also enforces uniqueness)
CREATE UNIQUE INDEX idx_email ON students(email);

-- Full-text index (for text search)
CREATE FULLTEXT INDEX idx_bio ON students(bio);

-- Drop an index
DROP INDEX idx_age ON students;

-- View indexes on a table (MySQL)
SHOW INDEX FROM students;
```

### When Indexes Help vs. Hurt

| Helps | Hurts |
|-------|-------|
| `WHERE` on indexed column | Too many indexes slow down INSERT/UPDATE/DELETE |
| `JOIN` on foreign keys | Low-cardinality columns (e.g., boolean) |
| `ORDER BY` on indexed column | Small tables (full scan is faster) |

> **Rule of thumb:** Index columns that appear frequently in `WHERE`, `JOIN ON`, or `ORDER BY` clauses.

---

## 26. Query Execution Order

SQL clauses are **written** in one order but **executed** in a different order:

```
Written order:       Execution order:
───────────────      ────────────────────────────
SELECT               1. FROM  (identify tables)
FROM                 2. JOIN  (combine tables)
JOIN                 3. WHERE (filter rows)
WHERE                4. GROUP BY (group rows)
GROUP BY             5. HAVING (filter groups)
HAVING               6. SELECT (compute columns)
ORDER BY             7. DISTINCT (remove duplicates)
LIMIT                8. ORDER BY (sort results)
                     9. LIMIT / OFFSET (paginate)
```

> **Why it matters:**
> - You **cannot** use a `SELECT` alias in `WHERE` (alias is created in step 6, WHERE runs in step 3)
> - You **can** use a `SELECT` alias in `ORDER BY`
> - `HAVING` can reference aggregate functions; `WHERE` cannot

---

## 27. Built-in Functions

### String Functions

```sql
SELECT UPPER(name), LOWER(name)        FROM students;  -- case
SELECT LENGTH(name)                    FROM students;  -- char count
SELECT SUBSTRING(name, 1, 3)          FROM students;  -- first 3 chars
SELECT CONCAT(name, ' (', grade, ')') FROM students;  -- concatenate
SELECT TRIM(name)                      FROM students;  -- remove whitespace
SELECT REPLACE(name, 'a', '@')        FROM students;  -- replace chars
SELECT INSTR(name, 'li')              FROM students;  -- position of 'li'
```

### Numeric Functions

```sql
SELECT ROUND(3.14159, 2);    -- 3.14
SELECT CEIL(3.2);            -- 4
SELECT FLOOR(3.9);           -- 3
SELECT ABS(-7);              -- 7
SELECT MOD(10, 3);           -- 1  (remainder)
SELECT POWER(2, 8);          -- 256
```

### Date Functions

```sql
SELECT NOW();                          -- current datetime
SELECT CURDATE();                      -- current date
SELECT YEAR(enrolled), MONTH(enrolled)
FROM students;
SELECT DATEDIFF('2026-01-01', enrolled) AS days_enrolled
FROM students;
SELECT DATE_ADD(enrolled, INTERVAL 1 YEAR) AS renewal
FROM students;
SELECT DATE_FORMAT(enrolled, '%d/%m/%Y')   -- formatted date
FROM students;
```

---

## 28. Performance & Best Practices

```sql
-- ✅ Select only what you need (avoid SELECT *)
SELECT id, name FROM students WHERE grade = 'A';

-- ✅ Use indexed columns in WHERE
-- ✅ Filter early — put the most restrictive condition first

-- ❌ Avoid functions on indexed columns in WHERE (disables index)
-- BAD:
WHERE YEAR(enrolled) = 2024
-- GOOD:
WHERE enrolled BETWEEN '2024-01-01' AND '2024-12-31';

-- ✅ Use EXPLAIN to analyse query plans
EXPLAIN SELECT * FROM students WHERE age > 20;

-- ✅ Use LIMIT when you only need a few rows
SELECT * FROM students ORDER BY age DESC LIMIT 10;

-- ✅ Prefer JOINs over correlated subqueries for large datasets

-- ✅ Avoid SELECT DISTINCT when you can use proper joins/grouping

-- ✅ Use batch inserts instead of many single inserts
INSERT INTO students (name, age) VALUES
  ('X', 20), ('Y', 21), ('Z', 22);
```

---

## 29. Entity-Relationship (ER) Concepts

| Concept | Description |
|---------|-------------|
| **Entity** | A real-world object → becomes a table |
| **Attribute** | A property of an entity → becomes a column |
| **Relationship** | Association between entities → foreign key or junction table |
| **Cardinality** | How many of one entity relate to another |

### Cardinality Types

| Type | Example | Implementation |
|------|---------|---------------|
| One-to-One (1:1) | Person ↔ Passport | Foreign key in either table |
| One-to-Many (1:N) | Student → Enrollments | FK in the "many" table |
| Many-to-Many (M:N) | Students ↔ Courses | Junction table (enrollments) |

---

## 30. Quick Reference — Common Patterns

```sql
-- Top N per group (e.g., top student per grade)
WITH ranked AS (
    SELECT *, RANK() OVER (PARTITION BY grade ORDER BY age DESC) AS rnk
    FROM students
)
SELECT * FROM ranked WHERE rnk = 1;

-- Running total
SELECT name, age,
    SUM(age) OVER (ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
    AS running_total
FROM students;

-- Pivot-like (conditional aggregation)
SELECT
    COUNT(CASE WHEN grade = 'A' THEN 1 END) AS grade_A,
    COUNT(CASE WHEN grade = 'B' THEN 1 END) AS grade_B,
    COUNT(CASE WHEN grade = 'C' THEN 1 END) AS grade_C
FROM students;

-- Delete duplicates, keep one
DELETE FROM students
WHERE id NOT IN (
    SELECT MIN(id) FROM students GROUP BY name, age
);

-- Upsert (INSERT or UPDATE)
INSERT INTO students (id, name, age) VALUES (1, 'Alice', 21)
ON DUPLICATE KEY UPDATE age = VALUES(age);  -- MySQL

-- PostgreSQL upsert
INSERT INTO students (id, name, age) VALUES (1, 'Alice', 21)
ON CONFLICT (id) DO UPDATE SET age = EXCLUDED.age;
```

---

## Learning Path

```
CREATE/INSERT → SELECT → WHERE/ORDER BY → Aggregates
→ GROUP BY/HAVING → JOINs → Subqueries → NULL/CASE
→ Set Operations → Window Functions → CTEs → Views
→ Transactions → Stored Procedures → Normalization
→ Indexes → Query Execution Order → Performance Tuning
```
