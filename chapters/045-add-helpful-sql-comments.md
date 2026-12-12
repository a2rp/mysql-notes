# Chapter 045 - Add Helpful SQL Comments

| [Previous: Store Reusable Queries with Procedures](./044-store-reusable-queries-with-procedures.md) | [Next: Understand MySQL Operators](./046-understand-mysql-operators.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 044
**Core idea:** Add Helpful SQL Comments with clear queries and practical examples.

## The idea

Comments document SQL for people reading or maintaining it. The database ignores comments during normal execution.

## Single-line comments

MySQL accepts # through the end of a line:

~~~sql
# Show products that need restocking
SELECT product_name, stock
FROM products
WHERE stock < 10;
~~~

Two hyphens followed by whitespace or a control character also start a line comment:

~~~sql
-- Review low-stock items
SELECT product_name, stock
FROM products
WHERE stock < 10;
~~~

## Block comments

~~~sql
/*
  This report lists products that are currently
  below the chosen stock threshold.
*/
SELECT product_name, stock
FROM products
WHERE stock < 10;
~~~

## Write comments that help

Explain why a non-obvious filter exists, what assumptions a report uses, or why a safe ordering matters. Avoid repeating the SQL in plain English without adding context. Do not place secrets in comments because scripts may be shared or logged.

## Questions with answers

1. Does a normal SQL comment change query results? No.
2. What starts a block comment? /* and it ends with */.
3. What must follow MySQL's -- marker? Whitespace or a control character.

## Exercises with solutions

1. Add a line comment above a query listing stationery items.

~~~sql
-- Compare prices for stationery items
SELECT product_name, price
FROM products
WHERE category = 'Stationery';
~~~

2. Add a block comment describing the report.

~~~sql
/*
  Count products in each category
  for the inventory overview.
*/
SELECT category, COUNT(*) AS product_count
FROM products
GROUP BY category;
~~~

## Coding challenge: document a safety check

Write a readable query with comments that explains why low-stock items are selected.

~~~sql
/*
  Prepare a restock review.
  A zero or low quantity may require a purchase order.
*/
SELECT product_name, stock
FROM products
WHERE stock < 10
ORDER BY stock, product_name;
~~~

The comments describe the report's purpose and the threshold-based selection.

| [Previous: Store Reusable Queries with Procedures](./044-store-reusable-queries-with-procedures.md) | [Next: Understand MySQL Operators](./046-understand-mysql-operators.md) |
| --- | ---: |
## References

- [Comments](https://dev.mysql.com/doc/refman/8.4/en/comments.html)
