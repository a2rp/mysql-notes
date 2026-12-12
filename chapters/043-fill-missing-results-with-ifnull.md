# Chapter 043 - Fill Missing Results with IFNULL

| [Previous: Classify Results with CASE](./042-classify-results-with-case.md) | [Next: Store Reusable Queries with Procedures](./044-store-reusable-queries-with-procedures.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 042
**Core idea:** Fill Missing Results with IFNULL with clear queries and practical examples.

## The idea

IFNULL(value, fallback) returns the fallback when value is NULL; otherwise it returns value. It changes the displayed expression result, not the stored data.

## Replace missing values in output

~~~sql
SELECT product_name,
       IFNULL(description, 'Description not added') AS description
FROM products;
~~~

## Use IFNULL in calculations

~~~sql
SELECT customer_name,
       IFNULL(discount, 0) AS discount_amount
FROM customers;
~~~

The replacement should have a compatible type with the original expression.

## IFNULL compared with COALESCE

COALESCE(value1, value2, ...) returns the first non-NULL value from a list. IFNULL takes exactly two arguments:

~~~sql
SELECT COALESCE(nickname, first_name, 'Guest') AS display_name
FROM users;
~~~

## NULL is not the same as zero or empty text

IFNULL(price, 0) displays missing prices as zero, but the underlying price remains NULL. Choose a fallback that does not mislead users.

## Questions with answers

1. What does IFNULL return when its first argument is not NULL? The first argument.
2. Does IFNULL update the table? No, it only changes the query result.
3. Which function can check more than two alternatives? COALESCE.

## Exercises with solutions

1. Show a fallback for missing phone numbers.

~~~sql
SELECT customer_name,
       IFNULL(phone, 'Not provided') AS phone
FROM customers;
~~~

2. Display missing bonuses as 0.

~~~sql
SELECT employee_name, IFNULL(bonus, 0) AS bonus
FROM employees;
~~~

## Coding challenge: readable category report

Show each product description, using 'No description' when it is NULL, and sort by product name.

~~~sql
SELECT product_name,
       IFNULL(description, 'No description') AS description
FROM products
ORDER BY product_name;
~~~

This makes missing data understandable without changing the stored row.

| [Previous: Classify Results with CASE](./042-classify-results-with-case.md) | [Next: Store Reusable Queries with Procedures](./044-store-reusable-queries-with-procedures.md) |
| --- | ---: |
## References

- [IFNULL() function](https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html#function_ifnull)
