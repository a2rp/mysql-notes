# Chapter 037 - Filter Groups with HAVING

| [Previous: Group Rows for Summary Results](./036-group-rows-for-summary-results.md) | [Next: Test Related Rows with EXISTS](./038-test-related-rows-with-exists.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 036
**Core idea:** Filter Groups with HAVING with clear queries and practical examples.

## The idea

HAVING filters groups after GROUP BY and aggregate calculations. WHERE filters individual rows before grouping.

## Keep groups meeting an aggregate condition

~~~sql
SELECT category, COUNT(*) AS product_count
FROM products
GROUP BY category
HAVING COUNT(*) >= 2;
~~~

## Combine row filtering and group filtering

~~~sql
SELECT category, SUM(stock) AS total_stock
FROM products
WHERE price > 100
GROUP BY category
HAVING SUM(stock) > 10
ORDER BY total_stock DESC;
~~~

Only products priced over 100 contribute to the category totals. Then HAVING keeps groups whose total stock exceeds 10.

## Filter a calculated aggregate

~~~sql
SELECT category, AVG(price) AS average_price
FROM products
GROUP BY category
HAVING AVG(price) > 300;
~~~

## Questions with answers

1. When is HAVING applied? After groups are formed.
2. Which clause filters individual rows? WHERE.
3. Can HAVING test an aggregate? Yes, such as HAVING COUNT(*) > 1.

## Exercises with solutions

1. Show categories containing at least two products.

~~~sql
SELECT category
FROM products
GROUP BY category
HAVING COUNT(*) >= 2;
~~~

2. Show categories with total stock above 20.

~~~sql
SELECT category, SUM(stock) AS total_stock
FROM products
GROUP BY category
HAVING SUM(stock) > 20;
~~~

## Coding challenge: category availability report

Ignore products priced below 100, group the remaining rows by category, and keep categories with at least 10 total units.

~~~sql
SELECT category, SUM(stock) AS available_units
FROM products
WHERE price >= 100
GROUP BY category
HAVING SUM(stock) >= 10
ORDER BY available_units DESC;
~~~

WHERE chooses the contributing products; HAVING chooses which category summaries remain.

| [Previous: Group Rows for Summary Results](./036-group-rows-for-summary-results.md) | [Next: Test Related Rows with EXISTS](./038-test-related-rows-with-exists.md) |
| --- | ---: |
## References

- [HAVING clause](https://dev.mysql.com/doc/refman/8.4/en/select.html)
