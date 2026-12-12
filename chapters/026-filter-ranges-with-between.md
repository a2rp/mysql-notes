# Chapter 026 - Filter Ranges with BETWEEN

| [Previous: Choose Values with IN](./025-choose-values-with-in.md) | [Next: Rename Result Columns with Aliases](./027-rename-result-columns-with-aliases.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 025
**Core idea:** Filter Ranges with BETWEEN with clear queries and practical examples.

## The idea

BETWEEN tests whether a value falls inside an inclusive range. Both endpoints are included. NOT BETWEEN selects values outside that range.

## Numeric ranges

~~~sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 100 AND 700;
~~~

A value of exactly 100 or 700 is included.

## Text and date ranges

BETWEEN can compare text and dates according to their ordering rules:

~~~sql
SELECT product_name
FROM products
WHERE product_name BETWEEN 'A' AND 'M';
~~~

For date ranges, use explicit date literals and understand that endpoints are inclusive:

~~~sql
SELECT order_id, order_date
FROM orders
WHERE order_date BETWEEN '2026-01-01' AND '2026-01-31';
~~~

When order_date includes a time component, a half-open range is often clearer for an entire month:

~~~sql
WHERE order_date >= '2026-01-01'
  AND order_date < '2026-02-01'
~~~

## Exclude a range

~~~sql
SELECT product_name, price
FROM products
WHERE price NOT BETWEEN 100 AND 700;
~~~

## Questions with answers

1. Are BETWEEN endpoints included? Yes.
2. What does NOT BETWEEN select? Values below the lower endpoint or above the upper endpoint.
3. What is an alternative to BETWEEN? Combine >= and <= with AND.

## Exercises with solutions

1. Find products priced from 200 through 700.

~~~sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 200 AND 700;
~~~

2. Find products with stock from 5 through 20.

~~~sql
SELECT product_name, stock
FROM products
WHERE stock BETWEEN 5 AND 20;
~~~

## Coding challenge: mid-range products

Return products priced from 100 to 700 inclusive with at least 5 in stock, lowest price first.

~~~sql
SELECT product_name, price, stock
FROM products
WHERE price BETWEEN 100 AND 700
  AND stock >= 5
ORDER BY price;
~~~

The range endpoints are inclusive, and the additional condition narrows the result.

| [Previous: Choose Values with IN](./025-choose-values-with-in.md) | [Next: Rename Result Columns with Aliases](./027-rename-result-columns-with-aliases.md) |
| --- | ---: |
## References

- [BETWEEN operator](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html#operator_between)
