| [Previous: Limit Query Results](016-limit-query-results.md) | [Next: Find Minimum and Maximum Values](018-find-minimum-and-maximum-values.md) |
| --- | ---: |

# 017 - Summarize Data with Aggregate Functions

**Course section:** Querying and changing data  
**Prerequisites:** Chapters 001 to 016, or familiarity with the products practice table.  
**Core idea:** Aggregate functions calculate a single summary from many input rows, such as a count, total, minimum, maximum, or average.

## Turn many rows into a summary

An aggregate function processes multiple rows and returns a summary value. Common functions include COUNT, SUM, AVG, MIN, and MAX.

~~~sql
SELECT COUNT(*) AS product_count
FROM products;
~~~

COUNT(*) counts rows. It returns one summary row even when the table has no records.

~~~sql
SELECT
    MIN(price) AS lowest_price,
    MAX(price) AS highest_price,
    AVG(price) AS average_price
FROM products;
~~~

This asks MySQL to calculate three summaries over the same set of rows.

## Summarize only matching rows

WHERE filters rows before the aggregate is calculated:

~~~sql
SELECT AVG(price) AS average_stationery_price
FROM products
WHERE category = 'Stationery';
~~~

The average uses only rows that passed the filter.

## NULL behavior matters

Most aggregate functions ignore NULL values in the expression they process. COUNT(*) counts rows regardless of NULL values. COUNT(column) counts only rows where that column is not NULL.

~~~sql
SELECT
    COUNT(*) AS all_rows,
    COUNT(category) AS rows_with_category
FROM products;
~~~

If category is NOT NULL for every product, the two counts match.

## Add summaries by category

~~~sql
SELECT category, COUNT(*) AS items_in_category
FROM products
GROUP BY category
ORDER BY category;
~~~

GROUP BY forms a separate group for each category, and the aggregate is calculated for each group. A later chapter covers grouping in detail.

## Solved review questions

### Question 1: Does COUNT(*) count rows with NULL values?

**Answer:** Yes. It counts rows, not a specific column value.

### Question 2: Does AVG(price) change stored prices?

**Answer:** No. It returns a summary value in the result.

### Question 3: What does GROUP BY do before an aggregate is shown?

**Answer:** It partitions rows into groups, then the aggregate is calculated for each group.

## Solved exercises

### Exercise 1: Count products

~~~sql
SELECT COUNT(*) AS number_of_products
FROM products;
~~~

### Exercise 2: Find the average price of stocked items

~~~sql
SELECT AVG(price) AS average_stocked_price
FROM products
WHERE stock > 0;
~~~

## Solved coding challenge

Return the number of stocked products and their combined inventory value.

~~~sql
SELECT
    COUNT(*) AS stocked_product_count,
    SUM(price * stock) AS stocked_inventory_value
FROM products
WHERE stock > 0;
~~~

The WHERE filter is applied first. SUM then adds the calculated price-times-stock value for each remaining row.

| [Previous: Limit Query Results](016-limit-query-results.md) | [Next: Find Minimum and Maximum Values](018-find-minimum-and-maximum-values.md) |
| --- | ---: |
## References

- [Aggregate functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
