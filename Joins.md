# SQL Joins — From the Ground Up

---

## Why Do Joins Exist?

In a relational database, data is split across multiple tables to avoid repetition. For example:

**students**
| id | name | grade |
|----|------|-------|
| 1 | Alice | A |
| 2 | Bob | B |
| 3 | Carol | A |

**enrollments**
| student_id | course_id |
|-----------|-----------|
| 1 | 101 |
| 1 | 102 |
| 2 | 101 |

**courses**
| course_id | title |
|-----------|-------|
| 101 | Math |
| 102 | Science |
| 103 | History |

A **JOIN** lets you combine these tables back together when you need data from more than one.

---

## The Foundation — Cartesian Product

Before joins, understand the **Cartesian product** (`CROSS JOIN`). It pairs **every row** from table A with **every row** from table B:

```sql
SELECT * FROM students CROSS JOIN courses;
-- 3 students × 3 courses = 9 rows (most nonsensical)
```

This is almost never what you want — it's just the mathematical starting point. A **join** is a Cartesian product **+ a condition** that keeps only the meaningful pairs.

---

## 1. INNER JOIN

> "Give me rows where there is a **match in both tables**."

```sql
SELECT students.name, courses.title
FROM students
INNER JOIN enrollments ON students.id = enrollments.student_id
INNER JOIN courses     ON enrollments.course_id = courses.course_id;
```

**Result:**

| name | title |
|------|-------|
| Alice | Math |
| Alice | Science |
| Bob | Math |

Carol is **not here** — she has no enrollment row. Course 103 (History) is **not here** — nobody enrolled in it. Only matched rows survive.

---

## 2. LEFT JOIN (LEFT OUTER JOIN)

> "Give me **all rows from the left table**, plus matched rows from the right. If there's no match, fill with NULL."

```sql
SELECT students.name, courses.title
FROM students
LEFT JOIN enrollments ON students.id = enrollments.student_id
LEFT JOIN courses     ON enrollments.course_id = courses.course_id;
```

**Result:**

| name | title |
|------|-------|
| Alice | Math |
| Alice | Science |
| Bob | Math |
| Carol | NULL |

Carol appears now, but her course is NULL because she has no enrollments. **The left table (students) is always fully preserved.**

---

## 3. RIGHT JOIN (RIGHT OUTER JOIN)

> "Give me **all rows from the right table**, plus matched rows from the left. If no match, fill with NULL."

```sql
SELECT students.name, courses.title
FROM enrollments
RIGHT JOIN courses ON enrollments.course_id = courses.course_id;
```

**Result:**

| name | title |
|------|-------|
| Alice | Math |
| Bob | Math |
| Alice | Science |
| NULL | History |

History appears with NULL for the student because no one enrolled in it. **The right table (courses) is always fully preserved.**

> In practice, RIGHT JOIN is rarely used — you can always flip the table order and use LEFT JOIN instead, which is more readable.

---

## 4. FULL OUTER JOIN

> "Give me **all rows from both tables**. Fill NULLs where there's no match on either side."

```sql
SELECT students.name, courses.title
FROM students
FULL OUTER JOIN enrollments ON students.id = enrollments.student_id
FULL OUTER JOIN courses     ON enrollments.course_id = courses.course_id;
```

**Result:**

| name | title |
|------|-------|
| Alice | Math |
| Alice | Science |
| Bob | Math |
| Carol | NULL |
| NULL | History |

Both the unenrolled student (Carol) and the empty course (History) appear. **Nothing is dropped.**

> MySQL doesn't support FULL OUTER JOIN natively — simulate it with `LEFT JOIN UNION RIGHT JOIN`:
> ```sql
> SELECT s.name, c.title FROM students s
> LEFT JOIN enrollments e ON s.id = e.student_id
> LEFT JOIN courses c     ON e.course_id = c.course_id
> UNION
> SELECT s.name, c.title FROM students s
> RIGHT JOIN enrollments e ON s.id = e.student_id
> RIGHT JOIN courses c     ON e.course_id = c.course_id;
> ```

---

## 5. SELF JOIN

> "Join a table **to itself**." Used when rows in a table relate to other rows in the same table.

```sql
-- employees(id, name, manager_id)  ← manager_id references id in the same table

SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

**Result:**

| employee | manager |
|----------|---------|
| Alice | NULL |
| Bob | Alice |
| Carol | Alice |

Alice's manager is NULL — she's the CEO (no manager). The trick is using **aliases** (`e` and `m`) to treat the same table as two separate ones.

---

## 6. CROSS JOIN

> "Give me **every possible combination** of rows from both tables." (Cartesian product)

```sql
SELECT students.name, courses.title
FROM students
CROSS JOIN courses;
-- 3 × 3 = 9 rows
```

**Use cases:** generating test data, pairing all possibilities (e.g., all sizes × all colours).

---

## The ON Clause

The `ON` clause defines what "matching" means:

```sql
-- Equijoin (most common) — match on equal IDs
JOIN enrollments ON students.id = enrollments.student_id

-- Theta join — match on a range condition
JOIN discounts ON students.age BETWEEN discounts.min_age AND discounts.max_age

-- Multiple conditions
JOIN schedule ON courses.id = schedule.course_id AND schedule.semester = 'Fall'
```

---

## Visual Summary

```
Table A      Table B
 ┌───┐        ┌───┐
 │ 1 │        │ 1 │
 │ 2 │        │ 2 │
 │ 3 │        │ 4 │
 └───┘        └───┘

INNER JOIN  →  rows 1, 2        (only matches)
LEFT  JOIN  →  rows 1, 2, 3     (all of A)
RIGHT JOIN  →  rows 1, 2, 4     (all of B)
FULL  JOIN  →  rows 1, 2, 3, 4  (everything)
CROSS JOIN  →  1×1, 1×2, 1×4, 2×1, 2×2...  (all combinations)
```

---

## Join Types — Reference Table

| Join Type | Returns | NULL-fills |
|-----------|---------|------------|
| `INNER JOIN` | Only rows with a match in **both** tables | Never |
| `LEFT JOIN` | All rows from **left** + matches from right | Right side when no match |
| `RIGHT JOIN` | All rows from **right** + matches from left | Left side when no match |
| `FULL OUTER JOIN` | All rows from **both** tables | Both sides when no match |
| `CROSS JOIN` | Every combination of rows | Never |
| `SELF JOIN` | A table joined to itself (use aliases) | Depends on join type used |

---

## Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Forgetting `ON` | Cartesian product (millions of rows) | Always specify the join condition |
| Joining on the wrong column | Nonsense results | Check which columns are the FK/PK pair |
| Using `WHERE` instead of `ON` for outer joins | Turns LEFT JOIN into INNER JOIN | Put optional filters in `ON` |
| Not aliasing in self-joins | Ambiguous column names | Always alias both copies of the table |

### The WHERE Trap

```sql
-- ❌ LOOKS like a LEFT JOIN but behaves like INNER JOIN
-- because WHERE filters out the NULL rows that LEFT JOIN added
SELECT s.name, c.title
FROM students s
LEFT JOIN enrollments e ON s.id = e.student_id
WHERE e.course_id = 101;  -- drops Carol because her e.course_id is NULL

-- ✅ Fix: move the filter into the ON clause
SELECT s.name, c.title
FROM students s
LEFT JOIN enrollments e ON s.id = e.student_id AND e.course_id = 101;
-- Carol still appears, with NULL for title
```

---

## Quick Decision Guide

```
Do you need only rows that exist in BOTH tables?  → INNER JOIN
Do you need unmatched rows from the left table?   → LEFT JOIN
Do you need unmatched rows from the right table?  → RIGHT JOIN
Do you need unmatched rows from BOTH tables?      → FULL OUTER JOIN
Relating a table to itself?                       → SELF JOIN (with aliases)
Need every combination of two sets?               → CROSS JOIN
```
