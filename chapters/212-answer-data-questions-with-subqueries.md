# Chapter 212 - Answer Data Questions with Subqueries

| [Previous: Chapter 211 - Follow a Steady MySQL Study Plan](./211-follow-a-steady-mysql-study-plan.md) | [Next: Chapter 213 - Protect Related Changes with Transactions](./213-protect-related-changes-with-transactions.md) |

**Course section:** Subqueries and advanced querying
**Prerequisites:** SELECT, WHERE, aggregate functions, and joins
**Core idea:** A subquery is a query placed inside another SQL statement. It supplies a value or rows that an outer query can use.

## What is a subquery?

An inner SELECT is wrapped in parentheses and used by an outer statement. Its result can be one value, a list of values, or a derived table.

~~~sql
SELECT column_name
FROM table_name
WHERE column_name = (
  SELECT value_column
  FROM another_table
);
~~~

Use an operator that matches the subquery result: a comparison operator for one value, IN for a list, EXISTS to check for rows, or a derived table in FROM.

## Practice data

Run this setup once in a MySQL session. Temporary tables disappear when the session ends.

~~~sql
DROP TEMPORARY TABLE IF EXISTS employees;
DROP TEMPORARY TABLE IF EXISTS departments;

CREATE TEMPORARY TABLE departments (
  department_id INT PRIMARY KEY,
  department_name VARCHAR(30) NOT NULL
);

INSERT INTO departments VALUES
  (1, 'Sales'),
  (2, 'Technology'),
  (3, 'Support');

CREATE TEMPORARY TABLE employees (
  employee_id INT PRIMARY KEY,
  employee_name VARCHAR(40) NOT NULL,
  department_id INT NULL,
  salary DECIMAL(10,2) NOT NULL
);

INSERT INTO employees VALUES
  (1, 'Ana', 1, 62000),
  (2, 'Ben', 1, 48000),
  (3, 'Chen', 2, 73000),
  (4, 'Diya', 2, 55000),
  (5, 'Emil', NULL, 40000);
~~~

## Common subquery patterns

### 1. Compare against one calculated value

This scalar subquery returns one value: the average salary.

~~~sql
SELECT employee_name, salary
FROM employees
WHERE salary > (
  SELECT AVG(salary)
  FROM employees
)
ORDER BY salary DESC;
~~~

**Result:** Chen (73000) and Ana (62000). The overall average is 55600.

### 2. Match a value against a list

Use IN when the inner query returns multiple values.

~~~sql
SELECT department_name
FROM departments
WHERE department_id IN (
  SELECT department_id
  FROM employees
  WHERE salary >= 60000
)
ORDER BY department_name;
~~~

**Result:** Sales and Technology each have an employee earning at least 60000.

### 3. Check whether matching rows exist

EXISTS is true when its subquery returns at least one row. The selected value inside the subquery is not returned.

~~~sql
SELECT d.department_name
FROM departments AS d
WHERE EXISTS (
  SELECT 1
  FROM employees AS e
  WHERE e.department_id = d.department_id
)
ORDER BY d.department_name;
~~~

**Result:** Sales and Technology. Support has no employees.

### 4. Find rows with no match

NOT EXISTS can find departments without employees.

~~~sql
SELECT d.department_name
FROM departments AS d
WHERE NOT EXISTS (
  SELECT 1
  FROM employees AS e
  WHERE e.department_id = d.department_id
);
~~~

**Result:** Support.

### 5. Use a correlated subquery

A correlated subquery refers to a value from the current outer row. This finds employees earning more than their department's average.

~~~sql
SELECT e.employee_name, e.department_id, e.salary
FROM employees AS e
WHERE e.department_id IS NOT NULL
  AND e.salary > (
    SELECT AVG(e2.salary)
    FROM employees AS e2
    WHERE e2.department_id = e.department_id
  )
ORDER BY e.department_id;
~~~

**Result:** Ana is above the Sales average of 55000; Chen is above the Technology average of 64000.

### 6. Calculate a related value in the SELECT list

A scalar correlated subquery can add a related count to each result row.

~~~sql
SELECT e.employee_name,
       (
         SELECT COUNT(*)
         FROM employees AS e2
         WHERE e2.department_id = e.department_id
       ) AS department_size
FROM employees AS e
WHERE e.department_id IS NOT NULL
ORDER BY e.employee_id;
~~~

**Result:** Ana and Ben each show 2; Chen and Diya each show 2.

### 7. Use a derived table

A subquery in FROM acts as a temporary result table. Give it an alias.

~~~sql
SELECT summary.department_id, summary.average_salary
FROM (
  SELECT department_id, AVG(salary) AS average_salary
  FROM employees
  WHERE department_id IS NOT NULL
  GROUP BY department_id
) AS summary
WHERE summary.average_salary >= 60000;
~~~

**Result:** Technology, with an average salary of 64000.

### 8. Use a subquery to select rows for an update

Preview the matching rows first. The derived table in the UPDATE avoids selecting directly from the same target table in this form.

~~~sql
SELECT employee_name, salary
FROM employees
WHERE salary < (SELECT AVG(salary) FROM employees);

UPDATE employees
SET salary = salary + 1000
WHERE salary < (
  SELECT average_salary
  FROM (
    SELECT AVG(salary) AS average_salary
    FROM employees
  ) AS salary_summary
);
~~~

**Result:** The preview shows below-average employees. The update adds 1000 to salaries that match its condition.

## Choosing the right pattern

| Need | Pattern |
| --- | --- |
| Compare to a calculated value | Scalar subquery with =, <, or > |
| Match any value from a result list | IN (subquery) |
| Check for a related row | EXISTS (subquery) |
| Find an outer row with no related row | NOT EXISTS (subquery) |
| Calculate a result for each outer row | Correlated subquery |
| Filter a grouped result | Subquery in FROM with an alias |

## Common mistakes

- A scalar subquery must return at most one row. If it can return several, use IN or another suitable pattern.
- A subquery used with IN should return one column.
- NOT IN can behave unexpectedly if its subquery returns NULL. NOT EXISTS is often safer when nullable values are possible.
- A correlated subquery depends on the current outer row; compare its performance with a join when tables grow.
- A derived table in FROM needs an alias.
- Test NULL with IS NULL, not with equality.

## Questions and answers

**Q: When should I use a scalar subquery?**

**Answer:** When the inner query returns one value, such as the average used in Example 1.

**Q: How are IN and EXISTS different?**

**Answer:** IN compares a value with values returned by a subquery. EXISTS checks whether that query returns any row.

**Q: Why can NOT IN be risky when NULL appears?**

**Answer:** A comparison with NULL is unknown, which can prevent rows from matching the expected condition. NOT EXISTS avoids that particular issue.

## Exercises with solutions

### Exercise 1: Find employees earning more than 60000

~~~sql
SELECT employee_name, salary
FROM employees
WHERE salary > (SELECT 60000)
ORDER BY salary DESC;
~~~

**Solution:** Chen (73000) and Ana (62000).

### Exercise 2: Find departments with an employee earning below 50000

~~~sql
SELECT department_name
FROM departments
WHERE department_id IN (
  SELECT department_id
  FROM employees
  WHERE salary < 50000
    AND department_id IS NOT NULL
)
ORDER BY department_name;
~~~

**Solution:** Sales, because Ben earns 48000.

### Exercise 3: Find departments with no employees

~~~sql
SELECT d.department_name
FROM departments AS d
WHERE NOT EXISTS (
  SELECT 1
  FROM employees AS e
  WHERE e.department_id = d.department_id
);
~~~

**Solution:** Support.

## Coding challenge: Find the highest-paid employee in each department

Return each department's highest-paid employee. Include every employee if there is a tie.

~~~sql
SELECT d.department_name, e.employee_name, e.salary
FROM departments AS d
INNER JOIN employees AS e
  ON e.department_id = d.department_id
WHERE e.salary = (
  SELECT MAX(e2.salary)
  FROM employees AS e2
  WHERE e2.department_id = d.department_id
)
ORDER BY d.department_name, e.employee_name;
~~~

**Solved result:** Sales - Ana - 62000; Technology - Chen - 73000. Support has no employee row to return.

## Key takeaways

- Match the result shape to the operator: one value, a list, or a derived table.
- Use a correlated subquery when the inner result depends on the current outer row.
- EXISTS and NOT EXISTS are useful for checking related rows.
- Consider NULL behavior and performance as the data grows.

| [Previous: Chapter 211 - Follow a Steady MySQL Study Plan](./211-follow-a-steady-mysql-study-plan.md) | [Next: Chapter 213 - Protect Related Changes with Transactions](./213-protect-related-changes-with-transactions.md) |
## References

- [Subqueries](https://dev.mysql.com/doc/refman/8.4/en/subqueries.html)
