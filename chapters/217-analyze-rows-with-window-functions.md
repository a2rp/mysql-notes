# Chapter 217 - Analyze Rows with Window Functions

| [Previous: Chapter 216 - Organize Queries with Common Table Expressions](./216-organize-queries-with-ctes.md) | [Next: Chapter 218 - Automate Data Actions with Triggers](./218-automate-data-actions-with-triggers.md) |

**Course section:** Advanced query patterns
**Prerequisites:** SELECT, aggregate functions, ORDER BY, and CTEs
**Core idea:** A window function calculates across related rows while keeping each row in the result. It is useful for rankings, running totals, and comparisons with neighboring rows.

## Window functions versus GROUP BY

GROUP BY combines rows into fewer summary rows. A window function adds a calculation beside each original row.

~~~sql
function_name(...) OVER (
  PARTITION BY group_column
  ORDER BY sort_column
)
~~~

- OVER defines the window of rows used for the calculation.
- PARTITION BY restarts the calculation for each group.
- ORDER BY defines the order used for rankings or running calculations.

## Practice data

~~~sql
DROP TEMPORARY TABLE IF EXISTS team_pay;

CREATE TEMPORARY TABLE team_pay (
  employee_id INT PRIMARY KEY,
  employee_name VARCHAR(30) NOT NULL,
  department VARCHAR(20) NOT NULL,
  salary INT NOT NULL
);

INSERT INTO team_pay VALUES
  (1, 'Ana', 'Sales', 62000),
  (2, 'Ben', 'Sales', 48000),
  (3, 'Cole', 'Sales', 48000),
  (4, 'Chen', 'Tech', 73000),
  (5, 'Diya', 'Tech', 55000),
  (6, 'Eli', 'Tech', 55000);
~~~

## Example 1: Number rows within each department

~~~sql
SELECT employee_name, department, salary,
       ROW_NUMBER() OVER (
         PARTITION BY department
         ORDER BY salary DESC, employee_name
       ) AS row_in_department
FROM team_pay;
~~~

**Result:** Each department gets a separate sequence beginning at 1. The employee name breaks salary ties consistently.

## Example 2: Compare RANK and DENSE_RANK

~~~sql
SELECT employee_name, department, salary,
       RANK() OVER (
         PARTITION BY department
         ORDER BY salary DESC
       ) AS salary_rank,
       DENSE_RANK() OVER (
         PARTITION BY department
         ORDER BY salary DESC
       ) AS dense_salary_rank
FROM team_pay
ORDER BY department, salary_rank, employee_name;
~~~

**Result:** In Sales, Ana ranks 1; Ben and Cole tie at rank 2. In Tech, Chen ranks 1; Diya and Eli tie at rank 2. RANK leaves a gap after a tie; DENSE_RANK does not.

## Example 3: Calculate each employee's share of department payroll

~~~sql
SELECT employee_name, department, salary,
       SUM(salary) OVER (PARTITION BY department) AS department_payroll,
       ROUND(
         100.0 * salary / SUM(salary) OVER (PARTITION BY department),
         1
       ) AS payroll_percent
FROM team_pay
ORDER BY department, employee_name;
~~~

**Result:** Each row remains visible and shows the department total and the employee's percentage of it.

## Example 4: Build a running payroll total

~~~sql
SELECT employee_name, department, salary,
       SUM(salary) OVER (
         PARTITION BY department
         ORDER BY employee_id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_payroll
FROM team_pay
ORDER BY department, employee_id;
~~~

**Result:** The running total resets for each department and accumulates salaries in employee_id order.

## Example 5: Compare each row with the previous row

~~~sql
SELECT employee_name, department, salary,
       LAG(salary) OVER (
         PARTITION BY department
         ORDER BY salary DESC, employee_name
       ) AS previous_salary
FROM team_pay
ORDER BY department, salary DESC, employee_name;
~~~

**Result:** The highest-paid person in each group has NULL for previous_salary. Each later row sees the prior row's salary.

## Example 6: Filter a window result with a CTE

Window results are calculated after WHERE, so use an outer query or CTE to filter them.

~~~sql
WITH ranked_pay AS (
  SELECT employee_name, department, salary,
         ROW_NUMBER() OVER (
           PARTITION BY department
           ORDER BY salary DESC, employee_name
         ) AS position_in_department
  FROM team_pay
)
SELECT employee_name, department, salary
FROM ranked_pay
WHERE position_in_department = 1;
~~~

**Result:** Ana is the top-paid Sales employee and Chen is the top-paid Tech employee.

## Common mistakes

- Omitting PARTITION BY ranks across the entire result instead of restarting per group.
- A window ORDER BY controls calculation order; the outer ORDER BY controls displayed row order.
- ROW_NUMBER assigns a unique sequence even when values tie; RANK and DENSE_RANK preserve ties.
- A window function cannot normally be filtered in the same query's WHERE clause; filter it from an outer query.
- Specify a deterministic tie-breaker when the exact row order matters.
- Window calculations keep rows; use GROUP BY when you want one result row per group.

## Questions and answers

**Q: Does a window function remove detail rows?**

**Answer:** No. It adds a calculation to each row in the result.

**Q: What is the difference between RANK and DENSE_RANK?**

**Answer:** Both give tied rows the same rank. RANK leaves a gap after the tie, while DENSE_RANK uses the next consecutive rank.

**Q: Why use an outer query to filter ROW_NUMBER?**

**Answer:** WHERE is evaluated before the window calculation, so the alias is not ready for that same WHERE clause.

## Exercises with solutions

### Exercise 1: Rank salaries within each department

~~~sql
SELECT employee_name, department, salary,
       DENSE_RANK() OVER (
         PARTITION BY department
         ORDER BY salary DESC
       ) AS salary_rank
FROM team_pay;
~~~

**Solution:** Ana and Chen rank 1 in their departments; the tied lower salaries rank 2.

### Exercise 2: Show each department's average beside every employee

~~~sql
SELECT employee_name, department, salary,
       AVG(salary) OVER (PARTITION BY department) AS department_average
FROM team_pay;
~~~

**Solution:** Sales average is 52666.67; Tech average is 61000. Each employee row remains in the output.

### Exercise 3: What does LAG return for the first row in each ordered partition?

**Solution:** NULL, unless a default value is supplied as an additional argument.

## Coding challenge: Return the top two earners per department

~~~sql
WITH ranked_pay AS (
  SELECT employee_name, department, salary,
         ROW_NUMBER() OVER (
           PARTITION BY department
           ORDER BY salary DESC, employee_name
         ) AS row_number_in_department
  FROM team_pay
)
SELECT employee_name, department, salary
FROM ranked_pay
WHERE row_number_in_department <= 2
ORDER BY department, row_number_in_department;
~~~

**Solved result:** Sales: Ana (62000), Ben (48000). Tech: Chen (73000), Diya (55000). The alphabetical tie-breaker chooses Ben before Cole and Diya before Eli.

## Key takeaways

- Use window functions for rankings and running calculations without collapsing detail rows.
- PARTITION BY defines independent groups.
- Use a CTE or derived table to filter calculated window results.
- Add tie-breakers when output must be deterministic.

| [Previous: Chapter 216 - Organize Queries with Common Table Expressions](./216-organize-queries-with-ctes.md) | [Next: Chapter 218 - Automate Data Actions with Triggers](./218-automate-data-actions-with-triggers.md) |
## References

- [Window functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html)
