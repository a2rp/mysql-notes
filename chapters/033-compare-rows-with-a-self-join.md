# Chapter 033 - Compare Rows with a Self Join

| [Previous: Generate Combinations with CROSS JOIN](./032-generate-combinations-with-cross-join.md) | [Next: Combine Query Results with UNION](./034-combine-query-results-with-union.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 032
**Core idea:** Compare Rows with a Self Join with clear queries and practical examples.

## The idea

A self join joins a table to itself. Give each use of the table a different alias so the query can compare one row with another.

## Employee and manager

Suppose employees(employee_id, employee_name, manager_id) stores a manager's employee_id:

~~~sql
SELECT worker.employee_name AS employee,
       manager.employee_name AS manager
FROM employees AS worker
LEFT JOIN employees AS manager
  ON worker.manager_id = manager.employee_id
ORDER BY worker.employee_name;
~~~

LEFT JOIN keeps employees without a manager, such as a top-level leader.

## Find pairs from the same city

~~~sql
SELECT a.customer_name, b.customer_name, a.city
FROM customers AS a
JOIN customers AS b
  ON a.city = b.city
 AND a.customer_id < b.customer_id;
~~~

The key comparison avoids pairing a row with itself and avoids displaying each pair twice.

## Questions with answers

1. Why use two aliases? They identify the two logical roles played by the same table.
2. Why use LEFT JOIN for employees and managers? It preserves employees whose manager_id is NULL.
3. How can duplicate pairs be avoided? Use a consistent key ordering such as a.id < b.id.

## Exercises with solutions

1. Show each employee and their manager.

~~~sql
SELECT e.employee_name, m.employee_name AS manager_name
FROM employees AS e
LEFT JOIN employees AS m
  ON e.manager_id = m.employee_id;
~~~

2. Find products with the same price, without pairing a row with itself.

~~~sql
SELECT a.product_name, b.product_name, a.price
FROM products AS a
JOIN products AS b
  ON a.price = b.price
 AND a.product_id < b.product_id;
~~~

## Coding challenge: employee reporting lines

Return employee, manager, and manager identifier for every employee, including the top-level manager.

~~~sql
SELECT e.employee_name AS employee,
       m.employee_name AS manager,
       e.manager_id
FROM employees AS e
LEFT JOIN employees AS m
  ON e.manager_id = m.employee_id
ORDER BY e.manager_id, e.employee_name;
~~~

The self join connects the manager_id to another row's employee_id.

| [Previous: Generate Combinations with CROSS JOIN](./032-generate-combinations-with-cross-join.md) | [Next: Combine Query Results with UNION](./034-combine-query-results-with-union.md) |
| --- | ---: |
## References

- [Self-joins](https://dev.mysql.com/doc/refman/8.4/en/join.html)
