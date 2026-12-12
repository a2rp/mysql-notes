# Chapter 036 - Group Rows for Summary Results

| [Previous: Keep Duplicate Results with UNION ALL](./035-keep-duplicate-results-with-union-all.md) | [Next: Filter Groups with HAVING](./037-filter-groups-with-having.md) |
| --- | ---: |

**Course section:** MySQL queries and relationships
**Prerequisites:** Chapter 035
**Core idea:** Group Rows for Summary Results with clear queries and practical examples.

## The idea

GROUP BY collects rows with matching values into groups. Aggregate functions such as COUNT, SUM, and AVG can then calculate one summary per group.

## Count products in each category

~~~sql
SELECT category, COUNT(*) AS product_count
FROM products
GROUP BY category
ORDER BY category;
~~~

## Calculate totals and averages

~~~sql
SELECT category,
       SUM(stock) AS total_stock,
       ROUND(AVG(price), 2) AS average_price
FROM products
GROUP BY category;
~~~

## Group by more than one column

~~~sql
SELECT category, stock, COUNT(*) AS product_count
FROM products
GROUP BY category, stock
ORDER BY category, stock;
~~~

Each unique category-stock pair forms a group.

## Filter rows before grouping

~~~sql
SELECT category, AVG(price) AS average_price
FROM products
WHERE stock > 0
GROUP BY category;
~~~

WHERE filters individual source rows before groups are made. HAVING filters groups after aggregation.

## Questions with answers

1. What does GROUP BY do? It forms groups from rows that share selected values.
2. Can aggregate functions be used with groups? Yes, they calculate a value for each group.
3. Does WHERE filter groups? No, it filters rows before grouping.

## Exercises with solutions

1. Count products per category.

~~~sql
SELECT category, COUNT(*) AS product_count
FROM products
GROUP BY category;
~~~

2. Find total stock per category.

~~~sql
SELECT category, SUM(stock) AS total_stock
FROM products
GROUP BY category;
~~~

## Coding challenge: category inventory report

For each category, show product count, total stock, and average price, ordered by total stock descending.

~~~sql
SELECT category,
       COUNT(*) AS product_count,
       SUM(stock) AS total_stock,
       ROUND(AVG(price), 2) AS average_price
FROM products
GROUP BY category
ORDER BY total_stock DESC;
~~~

Each output row represents one category rather than one product.

| [Previous: Keep Duplicate Results with UNION ALL](./035-keep-duplicate-results-with-union-all.md) | [Next: Filter Groups with HAVING](./037-filter-groups-with-having.md) |
| --- | ---: |
## References

- [GROUP BY clause](https://dev.mysql.com/doc/refman/8.4/en/group-by-modifiers.html)
