| [Previous: Add Values with SUM](021-add-values-with-sum.md) | [Next: Search Text with LIKE](023-search-text-with-like.md) |
| --- | ---: |

# 022 - Calculate Average Values with AVG

**Course section:** Summaries and text search  
**Prerequisites:** Chapters 001 to 021, or familiarity with the products practice table.  
**Core idea:** AVG calculates the arithmetic mean of non-NULL expression values in the selected rows.

## Calculate a simple average

~~~sql
SELECT AVG(price) AS average_price
FROM products;
~~~

AVG adds the non-NULL prices and divides by the count of those prices. It returns a decimal result when appropriate.

## Average after filtering

~~~sql
SELECT AVG(price) AS average_stocked_price
FROM products
WHERE stock > 0;
~~~

Products without stock do not contribute because they are removed by WHERE.

## Average values by category

~~~sql
SELECT category, AVG(price) AS category_average
FROM products
GROUP BY category
ORDER BY category;
~~~

This calculates one average for each category. GROUP BY will be covered in a dedicated lesson.

## Average is not always a weighted average

Suppose two orders have quantities 1 and 9 with unit prices 10 and 20. AVG(unit_price) is 15, because it averages the two rows. The quantity-weighted unit price is 19:

~~~sql
SELECT SUM(unit_price * quantity) / SUM(quantity) AS weighted_unit_price
FROM order_lines;
~~~

Use an ordinary average or a weighted average based on the question being asked.

## Solved review questions

### Question 1: How does AVG handle NULL values?

**Answer:** It ignores them and divides by the count of non-NULL expression values.

### Question 2: Does AVG(price) include products removed by WHERE?

**Answer:** No. WHERE filters rows before the aggregate runs.

### Question 3: When should a weighted average be used?

**Answer:** When each row represents a different amount of weight, such as different item quantities.

## Solved exercises

### Exercise 1: Find the average price of stationery

~~~sql
SELECT AVG(price) AS average_stationery_price
FROM products
WHERE category = 'Stationery';
~~~

### Exercise 2: Find the average stock among products that have stock

~~~sql
SELECT AVG(stock) AS average_positive_stock
FROM products
WHERE stock > 0;
~~~

## Solved coding challenge

Calculate average price and average stock for each category, counting only products that have stock.

~~~sql
SELECT
    category,
    AVG(price) AS average_price,
    AVG(stock) AS average_stock
FROM products
WHERE stock > 0
GROUP BY category
ORDER BY category;
~~~

Filtering happens before rows are grouped and averaged.

| [Previous: Add Values with SUM](021-add-values-with-sum.md) | [Next: Search Text with LIKE](023-search-text-with-like.md) |
| --- | ---: |

