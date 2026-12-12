# Chapter 022 - Calculate Average Values with AVG

| [Previous: Add Values with SUM](./021-add-values-with-sum.md) | [Next: Search Text with LIKE](./023-search-text-with-like.md) |
| --- | ---: |

**Course section:** MySQL queries and filtering
**Prerequisites:** Chapter 021
**Core idea:** Learn to calculate average values with avg with clear, reusable queries.

## The idea

AVG() calculates the arithmetic mean of numeric values in the rows that match a query. MySQL ignores NULL values in the selected column.

## Basic example

~~~sql
SELECT AVG(price) AS average_price
FROM products;
~~~

The result is the sum of non-NULL prices divided by their count. The alias makes the result column easier to read.

## Average with a filter

~~~sql
SELECT AVG(price) AS stationery_average
FROM products
WHERE category = 'Stationery';
~~~

AVG works with other numeric columns too:

~~~sql
SELECT AVG(stock) AS average_stock
FROM products;
~~~

## Round the result

Averages can contain many decimal places. ROUND() lets you choose the number to display:

~~~sql
SELECT ROUND(AVG(price), 2) AS average_price
FROM products;
~~~

## Group averages by category

~~~sql
SELECT category, ROUND(AVG(price), 2) AS average_price
FROM products
GROUP BY category
ORDER BY average_price DESC;
~~~

Each category gets its own average. Use WHERE to filter source rows before grouping.

## Common mistakes

- AVG(price) averages values, not rows or text.
- NULL prices are skipped; they are not treated as zero.
- WHERE filters individual rows before AVG is calculated.
- Integer-looking output does not mean the average was rounded in storage.

## Questions with answers

1. What does AVG(price) return? The arithmetic mean of the non-NULL price values in the selected rows.
2. How do you show two decimal places? Use ROUND(AVG(price), 2).
3. Does AVG include NULL as zero? No, NULL values are ignored.

## Exercises with solutions

1. Find the average price of all products.

~~~sql
SELECT AVG(price) AS average_price FROM products;
~~~

2. Find the average stock for products that are not out of stock.

~~~sql
SELECT AVG(stock) AS average_available_stock
FROM products
WHERE stock > 0;
~~~

## Coding challenge: category price report

Return each category with its average price, rounded to one decimal place, highest average first.

~~~sql
SELECT category, ROUND(AVG(price), 1) AS average_price
FROM products
GROUP BY category
ORDER BY average_price DESC;
~~~

The query groups products by category, computes a rounded mean for each group, and sorts the report.

| [Previous: Add Values with SUM](./021-add-values-with-sum.md) | [Next: Search Text with LIKE](./023-search-text-with-like.md) |
| --- | ---: |
## References

- [AVG() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_avg)
