# Relational Algebra

Relational Algebra is a **formal query language** that forms the theoretical foundation of SQL. It operates on relations (tables) and produces new relations as output. Every SQL query can be expressed as a relational algebra expression.

---

## Core Concepts

| Term | Meaning |
|------|---------|
| **Relation** | A table (set of tuples) |
| **Tuple** | A row in a table |
| **Attribute** | A column in a table |
| **Schema** | The structure: `Relation(attr1, attr2, ...)` |
| **Instance** | The actual data in the relation at a given time |

> Relational algebra is **set-based** — relations have no duplicate tuples and no ordering.

---

## 1. Fundamental Operations

There are 6 fundamental operations. All others are derived from these.

### 1.1 Selection — σ (sigma)

Filters **rows** that satisfy a condition. Equivalent to SQL `WHERE`.

$$\sigma_{\text{condition}}(R)$$

**Example:** Students older than 20

$$\sigma_{\text{age} > 20}(\text{Students})$$

```
σ_{grade = 'A'}(Students)
→ returns only rows where grade = 'A'
```

**Condition operators:** `=`, `≠`, `<`, `>`, `≤`, `≥`, `AND (∧)`, `OR (∨)`, `NOT (¬)`

---

### 1.2 Projection — π (pi)

Selects specific **columns**. Removes duplicates from the result. Equivalent to SQL `SELECT col1, col2`.

$$\pi_{\text{attr1, attr2}}(R)$$

**Example:** Get only name and grade from Students

$$\pi_{\text{name, grade}}(\text{Students})$$

> Combining selection and projection:
$$\pi_{\text{name}}(\sigma_{\text{grade = 'A'}}(\text{Students}))$$
> Read inside-out: first filter, then project.

---

### 1.3 Union — ∪

Combines all tuples from two relations. **Removes duplicates.**

$$R \cup S$$

**Requirements (union-compatible):**
- Same number of attributes
- Corresponding attributes have compatible domains

**Example:** Names of all students or alumni

$$\pi_{\text{name}}(\text{Students}) \cup \pi_{\text{name}}(\text{Alumni})$$

---

### 1.4 Set Difference — −

Tuples in R that are **not** in S.

$$R - S$$

**Example:** Students who are NOT enrolled in any course

$$\pi_{\text{student\_id}}(\text{Students}) - \pi_{\text{student\_id}}(\text{Enrollments})$$

---

### 1.5 Cartesian Product — × (Cross Product)

Combines **every tuple** of R with **every tuple** of S.

$$R \times S$$

If R has $m$ tuples and S has $n$ tuples → result has $m \times n$ tuples.

**Example:**

$$\text{Students} \times \text{Courses}$$

> On its own, the Cartesian product is rarely useful — it's the building block for joins.

---

### 1.6 Rename — ρ (rho)

Renames a relation or its attributes. Useful for self-joins and disambiguation.

$$\rho_{\text{NewName}}(R)$$
$$\rho_{\text{NewName(a1, a2, ...)}}(R)$$

**Example:** Rename Students to S

$$\rho_{S}(\text{Students})$$

**Example:** Rename attributes

$$\rho_{\text{Emp(eid, ename, mgr\_id)}}(\text{Employees})$$

---

## 2. Derived Operations

These are defined in terms of the fundamental 6.

### 2.1 Intersection — ∩

Tuples that appear in **both** R and S.

$$R \cap S = R - (R - S)$$

**Example:** Students who are also tutors

$$\pi_{\text{name}}(\text{Students}) \cap \pi_{\text{name}}(\text{Tutors})$$

---

### 2.2 Natural Join — ⋈

Joins two relations on **all common attributes**, keeping only one copy of those attributes. Equivalent to an inner join on equal-named columns.

$$R \bowtie S$$

**Example:**

$$\text{Enrollments} \bowtie \text{Courses}$$

> Automatically matches on `course_id` if it exists in both relations.

**Step-by-step expansion:**

$$R \bowtie S = \pi_{\text{required attrs}}(\sigma_{\text{R.common = S.common}}(R \times S))$$

---

### 2.3 Theta Join — ⋈_θ

A Cartesian product followed by a selection using any condition θ.

$$R \bowtie_{\theta} S = \sigma_{\theta}(R \times S)$$

**Example:** Students paired with courses where student age > course_min_age

$$\text{Students} \bowtie_{\text{age > min\_age}} \text{Courses}$$

---

### 2.4 Equijoin

A theta join where the condition uses only `=`.

$$R \bowtie_{\text{R.id = S.student\_id}} S$$

> Natural Join is an equijoin that also removes duplicate columns.

---

### 2.5 Division — ÷

Finds tuples in R that are associated with **all** tuples in S. Equivalent to "for all" queries.

$$R \div S$$

**When to use:** "Find students enrolled in **all** courses."

$$\pi_{\text{student\_id, course\_id}}(\text{Enrollments}) \div \pi_{\text{course\_id}}(\text{Courses})$$

**Formal definition:**

$$R \div S = \pi_{R-S}(R) - \pi_{R-S}((\pi_{R-S}(R) \times S) - R)$$

---

### 2.6 Outer Joins

Standard joins drop non-matching tuples. Outer joins **preserve** them, filling missing values with `NULL` (denoted ⊥).

| Symbol | Name | Preserves |
|--------|------|-----------|
| $R\ ⟕\ S$ | Left Outer Join | All tuples of R |
| $R\ ⟖\ S$ | Right Outer Join | All tuples of S |
| $R\ ⟗\ S$ | Full Outer Join | All tuples of both |

$$\text{Students}\ ⟕_{\text{students.id = enrollments.student\_id}}\ \text{Enrollments}$$

---

## 3. Summary Table

| Operation | Symbol | SQL Equivalent | Description |
|-----------|--------|---------------|-------------|
| Selection | σ | `WHERE` | Filter rows |
| Projection | π | `SELECT col` | Pick columns |
| Union | ∪ | `UNION` | Combine, no duplicates |
| Difference | − | `EXCEPT` | In R but not S |
| Cartesian Product | × | `CROSS JOIN` | All combinations |
| Rename | ρ | `AS` alias | Rename relation/attrs |
| Intersection | ∩ | `INTERSECT` | In both R and S |
| Natural Join | ⋈ | `NATURAL JOIN` | Join on common attrs |
| Theta Join | ⋈_θ | `JOIN ... ON` | Join with condition |
| Division | ÷ | — | "For all" queries |
| Left Outer Join | ⟕ | `LEFT JOIN` | Preserve left |
| Right Outer Join | ⟖ | `RIGHT JOIN` | Preserve right |
| Full Outer Join | ⟗ | `FULL OUTER JOIN` | Preserve both |

---

## 4. Expression Trees

Relational algebra expressions can be drawn as trees where:
- **Leaves** = base relations (tables)
- **Internal nodes** = operations
- **Root** = final result

**Example expression:**

$$\pi_{\text{name, title}}(\sigma_{\text{grade='A'}}(\text{Students} \bowtie \text{Enrollments} \bowtie \text{Courses}))$$

```
         π_{name, title}
               |
        σ_{grade = 'A'}
               |
              ⋈
            /    \
           ⋈    Courses
          /  \
    Students  Enrollments
```

---

## 5. Query Equivalences (Optimisation Rules)

The database engine rewrites algebra expressions to find the most efficient plan.

| Rule | Description |
|------|-------------|
| **Cascade of σ** | $\sigma_{c1 \land c2}(R) = \sigma_{c1}(\sigma_{c2}(R))$ — split conditions |
| **Commutativity of σ** | $\sigma_{c1}(\sigma_{c2}(R)) = \sigma_{c2}(\sigma_{c1}(R))$ |
| **Push σ down** | Apply selection as early as possible (reduces relation size before join) |
| **Cascade of π** | $\pi_{L1}(\pi_{L2}(R)) = \pi_{L1}(R)$ if $L1 \subseteq L2$ |
| **Commutativity of ⋈** | $R \bowtie S = S \bowtie R$ |
| **Associativity of ⋈** | $(R \bowtie S) \bowtie T = R \bowtie (S \bowtie T)$ |
| **Commutativity of ∪, ∩** | $R \cup S = S \cup R$ |

> **Key optimisation:** Push selections (σ) and projections (π) as far **down** the tree as possible to reduce the amount of data processed at each step.

---

## 6. Worked Examples

### Setup

```
Students(id, name, age, grade)
Courses(course_id, title, dept)
Enrollments(student_id, course_id, semester)
```

---

### Example 1 — Simple Filter + Project

**Query:** Names of all 'A' grade students

$$\pi_{\text{name}}(\sigma_{\text{grade = 'A'}}(\text{Students}))$$

SQL equivalent:
```sql
SELECT name FROM students WHERE grade = 'A';
```

---

### Example 2 — Join

**Query:** Names of students and the titles of courses they are enrolled in

$$\pi_{\text{name, title}}(\text{Students} \bowtie_{\text{Students.id = Enrollments.student\_id}} \text{Enrollments} \bowtie_{\text{Enrollments.course\_id = Courses.course\_id}} \text{Courses})$$

SQL equivalent:
```sql
SELECT s.name, c.title
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c     ON e.course_id = c.course_id;
```

---

### Example 3 — Set Difference

**Query:** Students who have never enrolled in any course

$$\pi_{\text{id}}(\text{Students}) - \pi_{\text{student\_id}}(\text{Enrollments})$$

SQL equivalent:
```sql
SELECT id FROM students
EXCEPT
SELECT student_id FROM enrollments;
```

---

### Example 4 — Division

**Query:** Students enrolled in **every** course in the 'CS' department

Let:
$$\text{CS\_Courses} = \pi_{\text{course\_id}}(\sigma_{\text{dept='CS'}}(\text{Courses}))$$
$$\text{Student\_Courses} = \pi_{\text{student\_id, course\_id}}(\text{Enrollments})$$

Then:
$$\text{Result} = \text{Student\_Courses} \div \text{CS\_Courses}$$

SQL equivalent (using NOT EXISTS):
```sql
SELECT DISTINCT student_id FROM enrollments e1
WHERE NOT EXISTS (
    SELECT course_id FROM courses WHERE dept = 'CS'
    EXCEPT
    SELECT course_id FROM enrollments e2
    WHERE e2.student_id = e1.student_id
);
```

---

### Example 5 — Self Join via Rename

**Query:** Pairs of students in the same grade

$$\rho_{S1}(\text{Students}) \bowtie_{\text{S1.grade = S2.grade} \land \text{S1.id < S2.id}} \rho_{S2}(\text{Students})$$

> The condition `S1.id < S2.id` avoids duplicate pairs and self-pairing.

SQL equivalent:
```sql
SELECT s1.name, s2.name, s1.grade
FROM students s1
JOIN students s2 ON s1.grade = s2.grade AND s1.id < s2.id;
```

---

## 7. Relational Algebra vs SQL Mapping

| Relational Algebra | SQL |
|-------------------|-----|
| $\sigma_{\text{cond}}(R)$ | `SELECT * FROM R WHERE cond` |
| $\pi_{\text{a,b}}(R)$ | `SELECT a, b FROM R` |
| $R \cup S$ | `... UNION ...` |
| $R - S$ | `... EXCEPT ...` |
| $R \cap S$ | `... INTERSECT ...` |
| $R \times S$ | `... CROSS JOIN ...` |
| $R \bowtie S$ | `... NATURAL JOIN ...` |
| $R \bowtie_\theta S$ | `... JOIN ... ON θ` |
| $R \div S$ | `WHERE NOT EXISTS (... EXCEPT ...)` |
| $\rho_{\text{NewName}}(R)$ | `R AS NewName` |

---

## 8. Extended Relational Algebra

Beyond the classical operators, extended RA adds:

| Operator | Description | SQL |
|----------|-------------|-----|
| **Duplicate elimination** δ | Remove duplicate tuples | `DISTINCT` |
| **Aggregation** γ | Group and aggregate | `GROUP BY` + aggregate functions |
| **Sorting** τ | Order tuples | `ORDER BY` |
| **Outer Union** | Union of non-union-compatible relations | — |

### Aggregation — γ

$$_{G}\gamma_{F}(R)$$

Where:
- $G$ = grouping attributes
- $F$ = aggregate functions (COUNT, SUM, AVG, MAX, MIN)

**Example:** Count students per grade

$$_{\text{grade}}\gamma_{\text{COUNT(id) AS total}}(\text{Students})$$

SQL equivalent:
```sql
SELECT grade, COUNT(id) AS total
FROM students
GROUP BY grade;
```

---

## Key Takeaways

1. **Selection σ** reduces rows — do it early.
2. **Projection π** reduces columns — do it early.
3. **Natural join ⋈** is the most common operation; always check common attributes.
4. **Division ÷** answers "for all" questions.
5. **Rename ρ** is essential for self-joins.
6. Every relational algebra expression maps directly to a SQL query.
7. Query optimisers convert SQL → relational algebra → optimised algebra → execution plan.
