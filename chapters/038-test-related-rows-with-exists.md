# Chapter 038 - Test Related Rows with EXISTS

| [Previous: Filter Groups with HAVING](./037-filter-groups-with-having.md) | [Next: Compare Values with ANY](./039-compare-values-with-any.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 037
**Core idea:** Test Related Rows with EXISTS with clear queries and practical examples.

## The idea

EXISTS tests whether a subquery returns at least one row. It produces a true or false condition and is often used to find rows that have a related record.

## Find customers who have placed an order

~~~sql
SELECT c.customer_id, c.customer_name
FROM customers AS c
WHERE EXISTS (
  SELECT 1
  FROM orders AS o
  WHERE o.customer_id = c.customer_id
);
~~~

The inner query is correlated: it checks orders for the current customer. SELECT 1 is a conventional way to show that only row existence matters.

## Find customers with no orders

~~~sql
SELECT c.customer_id, c.customer_name
FROM customers AS c
WHERE NOT EXISTS (
  SELECT 1
  FROM orders AS o
  WHERE o.customer_id = c.customer_id
);
~~~

## EXISTS compared with a join

A join returns matching combinations and can produce repeated outer rows when several matches exist. EXISTS answers only whether at least one match exists.

## Questions with answers

1. What does EXISTS check? Whether its subquery returns any row.
2. Does the selected value inside the subquery matter? Usually not; only row existence matters.
3. How do you find outer rows with no related row? Use NOT EXISTS.

## Exercises with solutions

1. Find departments that have at least one employee.

~~~sql
SELECT d.department_name
FROM departments AS d
WHERE EXISTS (
  SELECT 1 FROM employees AS e
  WHERE e.department_id = d.department_id
);
~~~

2. Find departments with no employees.

~~~sql
SELECT d.department_name
FROM departments AS d
WHERE NOT EXISTS (
  SELECT 1 FROM employees AS e
  WHERE e.department_id = d.department_id
);
~~~

## Coding challenge: products with a completed sale

Return products that appear in at least one completed order line.

~~~sql
SELECT p.product_id, p.product_name
FROM products AS p
WHERE EXISTS (
  SELECT 1
  FROM order_items AS oi
  JOIN orders AS o ON o.order_id = oi.order_id
  WHERE oi.product_id = p.product_id
    AND o.status = 'completed'
);
~~~

The correlated product_id condition connects each outer product to its possible sale rows.

| [Previous: Filter Groups with HAVING](./037-filter-groups-with-having.md) | [Next: Compare Values with ANY](./039-compare-values-with-any.md) |
| --- | ---: |
## References

- [EXISTS subquery](https://dev.mysql.com/doc/refman/8.4/en/exists-and-not-exists-subqueries.html)
