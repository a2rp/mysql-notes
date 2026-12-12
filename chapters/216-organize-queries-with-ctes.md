# Chapter 216 - Organize Queries with Common Table Expressions

| [Previous: Chapter 215 - Understand Concurrent Queries, Locks, and Isolation](./215-understand-concurrency-locks-and-isolation.md) | [Next: Chapter 217 - Analyze Rows with Window Functions](./217-analyze-rows-with-window-functions.md) |

**Course section:** Advanced query patterns
**Prerequisites:** SELECT, subqueries, UNION, and aggregate functions
**Core idea:** A common table expression (CTE) gives a named query result that can be reused by the main statement. A recursive CTE can build a sequence or walk hierarchical data.

## A basic CTE

A CTE starts with WITH, gives a temporary name to a query, then uses that name in the statement that follows.

~~~sql
WITH cte_name AS (
  SELECT ...
)
SELECT ...
FROM cte_name;
~~~

The CTE exists only for that one SQL statement. It does not create a permanent table.

## Example 1: Name a filtered result

~~~sql
WITH affordable_products AS (
  SELECT product_name, price
  FROM products
  WHERE price < 10
)
SELECT product_name, price
FROM affordable_products
ORDER BY price;
~~~

**Result:** Lists products under 10, ordered by price. This example assumes a products table with product_name and price columns.

## Example 2: Calculate a value, then filter with it

~~~sql
WITH department_totals AS (
  SELECT department_id, AVG(salary) AS average_salary
  FROM employees
  GROUP BY department_id
)
SELECT department_id, average_salary
FROM department_totals
WHERE average_salary >= 60000
ORDER BY average_salary DESC;
~~~

**Result:** Shows departments whose average salary is at least 60000.

## Example 3: Use more than one CTE

Separate the steps into readable named results. Define multiple CTEs with commas.

~~~sql
WITH employee_totals AS (
  SELECT department_id, COUNT(*) AS employee_count
  FROM employees
  GROUP BY department_id
),
high_headcount AS (
  SELECT department_id, employee_count
  FROM employee_totals
  WHERE employee_count >= 5
)
SELECT department_id, employee_count
FROM high_headcount
ORDER BY employee_count DESC;
~~~

**Result:** Lists departments with at least five employees.

## Example 4: Build a sequence with a recursive CTE

A recursive CTE has an anchor query, UNION ALL, and a recursive query that refers back to the CTE.

~~~sql
WITH RECURSIVE number_series AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1
  FROM number_series
  WHERE n < 5
)
SELECT n
FROM number_series;
~~~

**Result:** Five rows: 1, 2, 3, 4, 5.

## Example 5: Create a short date series

~~~sql
WITH RECURSIVE days AS (
  SELECT DATE('2026-01-01') AS day_value
  UNION ALL
  SELECT day_value + INTERVAL 1 DAY
  FROM days
  WHERE day_value < '2026-01-04'
)
SELECT day_value
FROM days;
~~~

**Result:** 2026-01-01 through 2026-01-04, one date per row.

## Example 6: Walk a simple hierarchy

Assume each employee has an optional manager_id that points to another employee_id.

~~~sql
WITH RECURSIVE reporting_chain AS (
  SELECT employee_id, employee_name, manager_id, 0 AS depth
  FROM employees
  WHERE employee_id = 10

  UNION ALL

  SELECT manager.employee_id,
         manager.employee_name,
         manager.manager_id,
         chain.depth + 1
  FROM employees AS manager
  INNER JOIN reporting_chain AS chain
    ON manager.employee_id = chain.manager_id
)
SELECT depth, employee_id, employee_name
FROM reporting_chain
ORDER BY depth;
~~~

**Result:** Starts with employee 10, then returns their manager, the manager's manager, and so on until no manager row matches.

## Recursive CTE safety

- Every recursive CTE needs a base case (anchor member).
- The recursive member must make progress toward a stopping condition.
- A missing or incorrect stop condition can generate too many rows.
- MySQL limits recursive depth. Keep sequences bounded and inspect the expected row count.
- Hierarchies can contain cycles in bad data. Add cycle protection when walking data that is not guaranteed to be a tree.

## CTE versus a subquery

| CTE | Subquery |
| --- | --- |
| Named at the start of one statement | Written at the point where its result is needed |
| Can make a multi-step query easier to read | Can be concise for one small calculation |
| Recursive form can build sequences and hierarchies | Does not provide the same recursive structure |
| Does not persist after the statement | Does not persist after the statement |

Choose the form that makes the logic easiest to understand; a CTE is not automatically faster.

## Questions and answers

**Q: Does a CTE create a permanent database table?**

**Answer:** No. Its name is available only inside the statement that follows its WITH clause.

**Q: What are the two parts of a recursive CTE?**

**Answer:** An anchor query that begins the result and a recursive query that adds rows until its stopping condition is met.

**Q: Why is a stop condition important?**

**Answer:** It ensures recursion ends after producing the intended rows.

## Exercises with solutions

### Exercise 1: Return the numbers 1 through 3

~~~sql
WITH RECURSIVE counter AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM counter WHERE n < 3
)
SELECT n FROM counter;
~~~

**Solution:** The result is 1, 2, 3.

### Exercise 2: Find categories with an average price above 20

~~~sql
WITH category_prices AS (
  SELECT category, AVG(price) AS average_price
  FROM products
  GROUP BY category
)
SELECT category, average_price
FROM category_prices
WHERE average_price > 20;
~~~

**Solution:** It returns only categories whose average price exceeds 20. The exact rows depend on the products table.

### Exercise 3: Why does this query stop?

~~~sql
WITH RECURSIVE counter AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM counter WHERE n < 3
)
SELECT n FROM counter;
~~~

**Solution:** The recursive member adds one only while n is less than 3. Once n reaches 3, no new row is produced.

## Coding challenge: Create a bounded number list

Generate even numbers from 2 through 10 with one recursive CTE.

~~~sql
WITH RECURSIVE even_numbers AS (
  SELECT 2 AS n
  UNION ALL
  SELECT n + 2
  FROM even_numbers
  WHERE n < 10
)
SELECT n
FROM even_numbers;
~~~

**Solved result:** 2, 4, 6, 8, 10. The anchor starts at 2 and the stop condition prevents values above 10.

## Key takeaways

- Use CTEs to give names to intermediate query results.
- Use WITH RECURSIVE for bounded sequences and hierarchical walks.
- Add a clear base case and stop condition.
- Choose CTEs for readability, not because they guarantee faster execution.

| [Previous: Chapter 215 - Understand Concurrent Queries, Locks, and Isolation](./215-understand-concurrency-locks-and-isolation.md) | [Next: Chapter 217 - Analyze Rows with Window Functions](./217-analyze-rows-with-window-functions.md) |
## References

- [Common table expressions](https://dev.mysql.com/doc/refman/8.4/en/with.html)
