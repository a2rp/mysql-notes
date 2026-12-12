# Chapter 046 - Understand MySQL Operators

| [Previous: Add Helpful SQL Comments](./045-add-helpful-sql-comments.md) | [All chapters](./) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 045
**Core idea:** Understand MySQL Operators with clear queries and practical examples.

## The idea

Operators perform calculations, compare values, combine conditions, or manipulate bits. They appear in SELECT expressions and query filters.

## Arithmetic operators

~~~sql
SELECT product_name,
       price * stock AS inventory_value,
       price + 10 AS price_with_fee
FROM products;
~~~

Common arithmetic operators include +, -, *, /, and % (remainder).

## Comparison operators

~~~sql
SELECT product_name, price
FROM products
WHERE price >= 300;
~~~

Comparisons include =, <>, !=, <, <=, >, and >=. For missing values use IS NULL or IS NOT NULL, not = NULL.

## Logical operators

~~~sql
SELECT product_name
FROM products
WHERE category = 'Outdoor' AND stock > 0;
~~~

AND requires both conditions, OR requires at least one, and NOT reverses a condition. Parentheses make mixed conditions explicit:

~~~sql
WHERE (category = 'Outdoor' OR category = 'Home')
  AND stock > 0
~~~

## Precedence and parentheses

Multiplication and division are evaluated before addition and subtraction. Comparison operators are evaluated before logical AND and OR. Use parentheses when the intended order should be obvious:

~~~sql
SELECT (price + 10) * stock AS adjusted_value
FROM products;
~~~

## Bitwise operators

MySQL also provides bitwise operations such as &, |, ^, <<, and >>. These operate on integer bit patterns and are less common in everyday reporting queries.

## Questions with answers

1. Which operator checks for NULL? IS NULL.
2. Which logical operator requires both conditions to be true? AND.
3. Why add parentheses? To make grouping and intended evaluation order clear.

## Exercises with solutions

1. Calculate the difference between a price and 100.

~~~sql
SELECT product_name, price - 100 AS difference
FROM products;
~~~

2. Select products that are either stationery or outdoor and have stock available.

~~~sql
SELECT product_name
FROM products
WHERE (category = 'Stationery' OR category = 'Outdoor')
  AND stock > 0;
~~~

## Coding challenge: inventory value tiers

Calculate stock value and label rows over 5,000 as high value, otherwise standard.

~~~sql
SELECT product_name,
       price * stock AS inventory_value,
       CASE WHEN price * stock > 5000
            THEN 'High value'
            ELSE 'Standard'
       END AS value_tier
FROM products
ORDER BY inventory_value DESC;
~~~

The arithmetic expression calculates value, comparison evaluates the threshold, and CASE chooses the label.

| [Previous: Add Helpful SQL Comments](./045-add-helpful-sql-comments.md) | [All chapters](./) |
| --- | ---: |
## References

- [Operators](https://dev.mysql.com/doc/refman/8.4/en/built-in-function-reference.html)
