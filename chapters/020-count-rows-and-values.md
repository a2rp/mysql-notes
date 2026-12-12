| [Previous: Find the Largest Value with MAX](019-find-the-largest-value-with-max.md) | [Next: Add Values with SUM](021-add-values-with-sum.md) |
| --- | ---: |

# 020 - Count Rows and Values with COUNT

**Course section:** Summaries and text search  
**Prerequisites:** Chapters 001 to 019, or familiarity with the products practice table.  
**Core idea:** COUNT(*) counts rows, while COUNT(column) counts non-NULL values in that column.

## Count table rows

~~~sql
SELECT COUNT(*) AS product_rows
FROM products;
~~~

COUNT(*) counts rows, including rows that contain NULL in some columns.

## Count known values in a column

~~~sql
SELECT COUNT(category) AS rows_with_category
FROM products;
~~~

COUNT(category) excludes rows where category is NULL. If the column is declared NOT NULL, its count matches COUNT(*).

## Count unique values

~~~sql
SELECT COUNT(DISTINCT category) AS unique_categories
FROM products;
~~~

This counts different non-NULL category values. Repeated category names count once.

## Count after filtering

~~~sql
SELECT COUNT(*) AS low_stock_items
FROM products
WHERE stock < 10;
~~~

WHERE first selects qualifying rows. COUNT then counts that selected set.

## Solved review questions

### Question 1: Which count includes rows when a particular column is NULL?

**Answer:** COUNT(*).

### Question 2: What does COUNT(category) omit?

**Answer:** Rows where category is NULL.

### Question 3: What does COUNT(DISTINCT category) count?

**Answer:** Different non-NULL category values.

## Solved exercises

### Exercise 1: Count out-of-stock products

~~~sql
SELECT COUNT(*) AS out_of_stock_count
FROM products
WHERE stock = 0;
~~~

### Exercise 2: Count unique stocked categories

~~~sql
SELECT COUNT(DISTINCT category) AS stocked_categories
FROM products
WHERE stock > 0;
~~~

## Solved coding challenge

Count the total products, products with a known price, and unique categories in a single result.

~~~sql
SELECT
    COUNT(*) AS total_products,
    COUNT(price) AS products_with_price,
    COUNT(DISTINCT category) AS unique_categories
FROM products;
~~~

The first count measures rows, the second counts non-NULL prices, and the third counts distinct non-NULL categories.

| [Previous: Find the Largest Value with MAX](019-find-the-largest-value-with-max.md) | [Next: Add Values with SUM](021-add-values-with-sum.md) |
| --- | ---: |
## References

- [COUNT() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_count)
