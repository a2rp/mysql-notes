| [Previous: Count Rows and Values with COUNT](020-count-rows-and-values.md) | [Next: Calculate Average Values with AVG](022-calculate-average-values-with-avg.md) |
| --- | ---: |

# 021 - Add Values with SUM

**Course section:** Summaries and text search  
**Prerequisites:** Chapters 001 to 020, or familiarity with the products practice table.  
**Core idea:** SUM adds the non-NULL values of an expression across the selected rows.

## Add values in a column

~~~sql
SELECT SUM(stock) AS total_units
FROM products;
~~~

SUM returns one total for the selected product rows. It ignores NULL values. If there are no non-NULL inputs, the result is NULL.

## Sum a filtered set

~~~sql
SELECT SUM(stock) AS stationery_units
FROM products
WHERE category = 'Stationery';
~~~

Only stationery rows contribute to the sum.

## Sum a calculated expression

~~~sql
SELECT SUM(price * stock) AS inventory_value
FROM products;
~~~

The expression calculates an extended value for each row, and SUM adds those values. The stored prices and stock values remain unchanged.

## Return both row count and total

~~~sql
SELECT
    COUNT(*) AS stocked_products,
    SUM(stock) AS total_units
FROM products
WHERE stock > 0;
~~~

The WHERE filter applies to both aggregate results.

## Solved review questions

### Question 1: Does SUM change data?

**Answer:** No. It returns a calculation in the result.

### Question 2: Are NULL values included as zero automatically?

**Answer:** No. SUM ignores NULL values. Use COALESCE only when treating a missing value as zero matches the meaning of the data.

### Question 3: What does SUM(price * stock) calculate?

**Answer:** It adds each product's price multiplied by its stock count.

## Solved exercises

### Exercise 1: Add stock across all products

~~~sql
SELECT SUM(stock) AS all_units
FROM products;
~~~

### Exercise 2: Calculate the value of Outdoor stock

~~~sql
SELECT SUM(price * stock) AS outdoor_inventory_value
FROM products
WHERE category = 'Outdoor';
~~~

## Solved coding challenge

For stocked products priced below 500, return the total number of units and the total inventory value.

~~~sql
SELECT
    SUM(stock) AS units_in_scope,
    SUM(price * stock) AS value_in_scope
FROM products
WHERE stock > 0
  AND price < 500;
~~~

Both sums use the same filtered set of rows.

| [Previous: Count Rows and Values with COUNT](020-count-rows-and-values.md) | [Next: Calculate Average Values with AVG](022-calculate-average-values-with-avg.md) |
| --- | ---: |
## References

- [SUM() aggregate function](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_sum)
